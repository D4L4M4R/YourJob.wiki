using System.Net;
using System.Net.Http;
using System.Text;
using System.Threading;
using Moq;
using Moq.Protected;
using FluentAssertions;
using Xunit;
using System;
using System.Linq;
using System.Collections.Generic;
using System.Text.Json;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    public partial class AutoscoutSubmitCampaignTests_L0
    {
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock)
            => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

        // -------------------------
        // SendListing tests
        // -------------------------

        [Fact]
        public async Task SendListing_WhenListingIdExists_ShouldReturnNeedsModificationTrue_AndSkipManageImagesAndDoCreateCall()
        {
            // arrange
            var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
            var client  = CreateHttpClient(handler);

            var sut = new Mock<AutoscoutSubmitCampaign>(
                "https://api.example.com/customers/{0}/listings",
                new UrlSettings(),
                client,
                new AutoscoutSettings(),
                TestHelper.GetMappingDictionary())
            { CallBase = true };

            var campaign = TestHelper.FillCampaign("myCampaign");
            // Inyecta ListingId en los CustomAttributes para simular "ya existe"
            var car = campaign.I18NItems.First().Car;
            car.CustomAttributes ??= new List<PartnerCommunicator.Abstractions.Models.CustomAttribute>();
            car.CustomAttributes.Add(new PartnerCommunicator.Abstractions.Models.CustomAttribute
            {
                Key = Constants.ListingId,
                Value = "ext1234"
            });

            // act
            var (needsModification, listingId) = await sut.Object.SendListing(campaign, new AutoscoutListing());

            // assert
            needsModification.Should().BeTrue();
            listingId.Should().Be("ext1234");

            sut.Verify(x => x.ManageImages(It.IsAny<string>(), It.IsAny<Car>(), It.IsAny<Campaign>()), Times.Never);
            sut.Verify(x => x.DoCreateCall(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()), Times.Never);
        }

        [Fact]
        public async Task SendListing_WhenCreatingNewListing_AndCreateOk_ShouldReturnListingId_AndCallManageImagesAndDoCreateCall()
        {
            // arrange
            var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
            var client  = CreateHttpClient(handler);

            var sut = new Mock<AutoscoutSubmitCampaign>(
                "https://api.example.com/customers/{0}/listings",
                new UrlSettings(),
                client,
                new AutoscoutSettings(),
                TestHelper.GetMappingDictionary())
            { CallBase = true };

            var campaign = TestHelper.FillCampaign("myCampaign");
            // Asegúrate de que NO hay ListingId
            campaign.I18NItems.First().Car.CustomAttributes?.RemoveAll(a => a.Key == Constants.ListingId);

            // Evita llamadas a modelos
            sut.Setup(x => x.CallAutoScoutToGetModels(It.IsAny<string>()))
               .ReturnsAsync(new List<Model>());

            // Stub de ManageImages -> devuelve imágenes y sin errores
            sut.Setup(x => x.ManageImages(It.IsAny<string>(), It.IsAny<Car>(), It.IsAny<Campaign>()))
               .ReturnsAsync((new List<Guid> { Guid.NewGuid() }, new List<Error>()));

            // Stub de DoCreateCall -> 200 OK con { "id": "ext1234" }
            var okResponse = new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent("{\"id\":\"ext1234\"}", Encoding.UTF8, "application/json")
            };
            sut.Setup(x => x.DoCreateCall(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()))
               .ReturnsAsync(okResponse);

            // act
            var (needsModification, listingId) = await sut.Object.SendListing(campaign, new AutoscoutListing());

            // assert
            needsModification.Should().BeFalse();
            listingId.Should().Be("ext1234");

            sut.Verify(x => x.ManageImages(It.IsAny<string>(), It.IsAny<Car>(), It.IsAny<Campaign>()), Times.Once);
            sut.Verify(x => x.DoCreateCall(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()), Times.Once);
        }

        [Fact]
        public async Task SendListing_WhenCreatingNewListing_AndCreateReturnsBadRequest_ShouldReturnNull_AndAddErrors()
        {
            // arrange
            var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
            var client  = CreateHttpClient(handler);

            var sut = new Mock<AutoscoutSubmitCampaign>(
                "https://api.example.com/customers/{0}/listings",
                new UrlSettings(),
                client,
                new AutoscoutSettings(),
                TestHelper.GetMappingDictionary())
            { CallBase = true };

            var campaign = TestHelper.FillCampaign("myCampaign");
            campaign.I18NItems.First().Car.CustomAttributes?.RemoveAll(a => a.Key == Constants.ListingId);

            sut.Setup(x => x.CallAutoScoutToGetModels(It.IsAny<string>()))
               .ReturnsAsync(new List<Model>());

            // ManageImages sin errores
            sut.Setup(x => x.ManageImages(It.IsAny<string>(), It.IsAny<Car>(), It.IsAny<Campaign>()))
               .ReturnsAsync((new List<Guid>(), new List<Error>()));

            // DoCreateCall -> 400
            var badResponse = new HttpResponseMessage(HttpStatusCode.BadRequest)
            {
                Content = new StringContent("{\"errors\":[{\"code\":\"E001\",\"message\":\"Bad data\"}]}", Encoding.UTF8, "application/json")
            };
            sut.Setup(x => x.DoCreateCall(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()))
               .ReturnsAsync(badResponse);

            // act
            var (needsModification, listingId) = await sut.Object.SendListing(campaign, new AutoscoutListing());

            // assert
            needsModification.Should().BeFalse();
            listingId.Should().BeNull();

            sut.Object.Errors.Should().NotBeEmpty("errors should be appended on 400");
        }

        // -------------------------
        // ModifyListing tests
        // -------------------------

        [Fact]
        public async Task ModifyListing_WhenImagesOk_AndPutOk_ShouldReturnTrue()
        {
            // arrange
            var sellerId = "SELL-1";
            var baseUrl  = "https://api.example.com/customers/{0}/listings";
            var listingId = "ext1234";
            var expectedPutUrl = $"https://api.example.com/customers/{sellerId}/listings/{listingId}";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);

            // PUT success
            handler.Protected()
                   .Setup<Task<HttpResponseMessage>>("SendAsync",
                       ItExpr.Is<HttpRequestMessage>(r =>
                           r.Method == HttpMethod.Put &&
                           r.RequestUri!.ToString() == expectedPutUrl),
                       ItExpr.IsAny<CancellationToken>())
                   .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK));

            var client = CreateHttpClient(handler);

            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings();

            var sut = new Mock<AutoscoutSubmitCampaign>(
                baseUrl, urlSettings, client, settings, TestHelper.GetMappingDictionary())
            { CallBase = true };

            // Prepara RequestUri (SetComponentSettings) y RequestObject
            sut.Object.SetComponentSettings();
            sut.Object.RequestObject = new AutoscoutListing { CrossReferenceId = "XREF-1" };

            // Mock del servicio de imágenes -> devuelve imágenes y sin errores
            var imgsService = new Mock<IImagesService>(MockBehavior.Strict);
            imgsService.Setup(s => s.GetListingImages(client, $"{string.Format(baseUrl, sellerId)}/{listingId}", listingId, sut.Object.RequestObject))
                       .ReturnsAsync((new List<Guid> { Guid.NewGuid() }, new List<Error>()));
            sut.Object._imagesService = imgsService.Object;

            // act
            var result = await sut.Object.ModifyListing(listingId);

            // assert
            result.Should().BeTrue();
            handler.Protected().Verify(
                "SendAsync",
                Times.Once(),
                ItExpr.Is<HttpRequestMessage>(r => r.Method == HttpMethod.Put && r.RequestUri!.ToString() == expectedPutUrl),
                ItExpr.IsAny<CancellationToken>());
        }

        [Fact]
        public async Task ModifyListing_WhenGetListingImagesReturnsErrors_ShouldReturnFalse_AndNotCallPut()
        {
            // arrange
            var sellerId = "SELL-2";
            var baseUrl  = "https://api.example.com/customers/{0}/listings";
            var listingId = "ext9999";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            var client  = CreateHttpClient(handler);

            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings();

            var sut = new Mock<AutoscoutSubmitCampaign>(
                baseUrl, urlSettings, client, settings, TestHelper.GetMappingDictionary())
            { CallBase = true };

            sut.Object.SetComponentSettings();
            sut.Object.RequestObject = new AutoscoutListing { CrossReferenceId = "XREF-2" };

            var imgsService = new Mock<IImagesService>(MockBehavior.Strict);
            imgsService.Setup(s => s.GetListingImages(client, $"{string.Format(baseUrl, sellerId)}/{listingId}", listingId, sut.Object.RequestObject))
                       .ReturnsAsync((new List<Guid>(), new List<Error> { new Error { Description = "fail", ErrorType = Error.Type.Error } }));
            sut.Object._imagesService = imgsService.Object;

            // act
            var result = await sut.Object.ModifyListing(listingId);

            // assert
            result.Should().BeFalse("when listing images returns errors, method should stop before PUT");
            handler.Protected().Verify(
                "SendAsync",
                Times.Never(),
                ItExpr.IsAny<HttpRequestMessage>(),
                ItExpr.IsAny<CancellationToken>());
        }

        [Fact]
        public async Task ModifyListing_WhenPutReturnsBadRequest_ShouldThrowCommunicationException()
        {
            // arrange
            var sellerId = "SELL-3";
            var baseUrl  = "https://api.example.com/customers/{0}/listings";
            var listingId = "ext777";
            var expectedPutUrl = $"https://api.example.com/customers/{sellerId}/listings/{listingId}";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);

            // PUT 400
            handler.Protected()
                   .Setup<Task<HttpResponseMessage>>("SendAsync",
                       ItExpr.Is<HttpRequestMessage>(r =>
                           r.Method == HttpMethod.Put &&
                           r.RequestUri!.ToString() == expectedPutUrl),
                       ItExpr.IsAny<CancellationToken>())
                   .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.BadRequest)
                   {
                       Content = new StringContent("{\"errors\":[{\"code\":\"E001\",\"message\":\"Bad data\"}]}", Encoding.UTF8, "application/json")
                   });

            var client = CreateHttpClient(handler);

            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings();

            var sut = new Mock<AutoscoutSubmitCampaign>(
                baseUrl, urlSettings, client, settings, TestHelper.GetMappingDictionary())
            { CallBase = true };

            sut.Object.SetComponentSettings();
            sut.Object.RequestObject = new AutoscoutListing { CrossReferenceId = "XREF-3" };

            var imgsService = new Mock<IImagesService>(MockBehavior.Strict);
            imgsService.Setup(s => s.GetListingImages(client, $"{string.Format(baseUrl, sellerId)}/{listingId}", listingId, sut.Object.RequestObject))
                       .ReturnsAsync((new List<Guid> { Guid.NewGuid() }, new List<Error>()));
            sut.Object._imagesService = imgsService.Object;

            // act + assert
            await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
                () => sut.Object.ModifyListing(listingId));
        }
    }
}
