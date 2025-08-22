using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using Moq;
using Moq.Protected;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    public class AutoscoutSubmitImages_Methods_L0_Tests : BaseTest
    {
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handler)
            => new HttpClient(handler.Object) { BaseAddress = new Uri("http://localhost/") };

        [Fact]
        public async Task DoPatchCall_WhenSuccessResponse_ShouldReturnTrue()
        {
            // arrange
            var baseUrl = "https://api.example.com";
            var sellerId = "SELLER_1";
            var listingId = "LIST_99";
            var images = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() };

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock.Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Patch &&
                        req.RequestUri!.ToString() == $"{baseUrl}/customers/{sellerId}/listings/{listingId}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK))
                .Verifiable();

            var client = CreateHttpClient(handlerMock);

            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings();
            var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, settings, urlSettings, TestHelper.GetMappingDictionary())
            { CallBase = true };

            // Aseguramos RequestUrl = _url (lo hace SetComponentSettings)
            sut.Object.SetComponentSettings();

            // act
            var ok = await sut.Object.DoPatchCall(images, listingId);

            // assert
            ok.Should().BeTrue("PATCH 200 should be treated as success");
            handlerMock.Protected().Verify(
                "SendAsync", Times.Once(),
                ItExpr.IsAny<HttpRequestMessage>(), ItExpr.IsAny<CancellationToken>());
        }

        [Fact]
        public async Task DoPatchCall_WhenNonSuccess_ShouldThrowCommunicationException()
        {
            // arrange
            var baseUrl = "https://api.example.com";
            var sellerId = "SELLER_1";
            var listingId = "LIST_99";

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock.Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Patch &&
                        req.RequestUri!.ToString() == $"{baseUrl}/customers/{sellerId}/listings/{listingId}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.BadRequest)
                {
                    Content = new StringContent("{\"error\":\"bad request\"}", Encoding.UTF8, "application/json")
                });

            var client = CreateHttpClient(handlerMock);

            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings();
            var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, settings, urlSettings, TestHelper.GetMappingDictionary())
            { CallBase = true };
            sut.Object.SetComponentSettings();

            // act + assert
            await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
                async () => await sut.Object.DoPatchCall(new List<Guid>(), listingId));
        }

        [Fact]
        public async Task ManageImages_ShouldCallServiceWithSellerIdAndUrl_AndReturnDictionary()
        {
            // arrange
            var sellerId = "SELLER_42";
            var expectedUrl = "https://upload.example.com/sellers/{0}/ads/{1}/images";
            var listingId = "LIST_10";
            var campaign = TestHelper.FillCampaign("myCampaign");

            var http = CreateHttpClient(new Mock<HttpMessageHandler>(MockBehavior.Loose));
            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings { SubmitImagesUrl = expectedUrl };

            var sut = new Mock<AutoscoutSubmitImages>("-", http, settings, urlSettings, TestHelper.GetMappingDictionary())
            { CallBase = true };

            // mock ImagesService
            var returned = new Dictionary<string, Guid>
            {
                { "front.jpg", Guid.NewGuid() },
                { "rear.jpg", Guid.NewGuid() }
            };

            var imagesServiceMock = new Mock<IImagesService>();
            imagesServiceMock
                .Setup(s => s.SendImages(
                    It.IsAny<HttpClient>(),
                    campaign.CampaignId,
                    sellerId,
                    listingId,
                    expectedUrl,
                    It.IsAny<IEnumerable<Uri>>()))
                .ReturnsAsync(returned)
                .Verifiable();

            sut.Object._imagesService = imagesServiceMock.Object;

            // Car puede estar vacío: no depende del mapper en este test
            var car = new Car();

            // act
            var result = await sut.Object.ManageImages(listingId, car, campaign);

            // assert
            result.Should().NotBeNull();
            result.Should().HaveCount(2);
            result.Should().BeEquivalentTo(returned);
            imagesServiceMock.Verify(s => s.SendImages(
                It.IsAny<HttpClient>(),
                campaign.CampaignId,
                sellerId,
                listingId,
                expectedUrl,
                It.IsAny<IEnumerable<Uri>>()), Times.Once);
        }

        [Fact]
        public async Task ModifyListing_WhenSuccess_ShouldReturnTrue()
        {
            // arrange
            var baseUrl = "https://api.example.com/listings";
            var listingId = "LIST_321";

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock.Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Put &&
                        req.RequestUri!.ToString() == $"{baseUrl}/{listingId}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK));

            var client = CreateHttpClient(handlerMock);

            var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            { CallBase = true };
            sut.Object.SetComponentSettings();

            // Para evitar nulls en el contenido, simulamos que ya hay un RequestObject
            sut.Object.GetType()
                .GetProperty("RequestObject", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                ?.SetValue(sut.Object, new AutoscoutListing());

            // act
            var ok = await sut.Object.ModifyListing(listingId);

            // assert
            ok.Should().BeTrue("PUT 200 should be treated as success");
        }

        [Fact]
        public async Task ModifyListing_WhenBadRequest_WithParsableError_ShouldAddErrorsAndThrow()
        {
            // arrange
            var baseUrl = "https://api.example.com/listings";
            var listingId = "LIST_321";

            // Shape aligned with your parsing path: {"errors":[{"code":"E1","message":"oops"}]}
            var errorJson = JsonSerializer.Serialize(new
            {
                errors = new[]
                {
                    new { code = "E1", message = "oops" },
                    new { code = "E2", message = "bad data" }
                }
            });

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock.Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Put &&
                        req.RequestUri!.ToString() == $"{baseUrl}/{listingId}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.BadRequest)
                {
                    Content = new StringContent(errorJson, Encoding.UTF8, "application/json")
                });

            var client = CreateHttpClient(handlerMock);

            var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            { CallBase = true };
            sut.Object.SetComponentSettings();

            // Seed a non-null RequestObject to avoid null content issues
            sut.Object.GetType()
                .GetProperty("RequestObject", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                ?.SetValue(sut.Object, new AutoscoutListing());

            // act
            var ex = await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
                () => sut.Object.ModifyListing(listingId));

            // assert: errors should have been added before throwing
            sut.Object.Errors.Should().NotBeEmpty("errors should be recorded on 400 with valid error payload");
            sut.Object.Errors.All(e => e.ErrorType == Error.Type.Error).Should().BeTrue();
            sut.Object.Errors.Count.Should().BeGreaterThanOrEqualTo(1);
        }

        [Fact]
        public async Task ModifyListing_WhenBadRequest_WithUnparsableBody_ShouldAddRawContentAsErrorAndThrow()
        {
            // arrange
            var baseUrl = "https://api.example.com/listings";
            var listingId = "LIST_321";

            var invalidBody = "this is not json";

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock.Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Put &&
                        req.RequestUri!.ToString() == $"{baseUrl}/{listingId}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.BadRequest)
                {
                    Content = new StringContent(invalidBody, Encoding.UTF8, "text/plain")
                });

            var client = CreateHttpClient(handlerMock);

            var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            { CallBase = true };
            sut.Object.SetComponentSettings();

            sut.Object.GetType()
                .GetProperty("RequestObject", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                ?.SetValue(sut.Object, new AutoscoutListing());

            // act
            var ex = await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
                () => sut.Object.ModifyListing(listingId));

            // assert
            sut.Object.Errors.Should().HaveCount(1, "one raw-content error should be recorded when body cannot be parsed");
            sut.Object.Errors.First().ErrorType.Should().Be(Error.Type.Error);
        }
    }
}
