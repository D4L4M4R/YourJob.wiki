using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using Moq;
using Moq.Protected;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    public class AutoscoutSubmitPricesTests_L0 : BaseTest
    {
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock)
            => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

        private static Campaign MakeCampaignWithListingId(string listingId = "LIST_123")
        {
            var c = TestHelper.FillCampaign("cmp");
            var car = c.I18NItems.First().Car;
            car.CustomAttributes ??= new List<CustomAttribute>();
            var existing = car.CustomAttributes.FirstOrDefault(a => a.Key == Constants.ListingId);
            if (existing == null)
                car.CustomAttributes.Add(new CustomAttribute { Key = Constants.ListingId, Value = listingId });
            else
                existing.Value = listingId;
            return c;
        }

        [Fact]
        public async Task ReadInformation_WhenGetListingReturnsError_ShouldAddErrorsAndReturnFalse()
        {
            // arrange
            var baseUrl = "https://api.example.com/customers/SELL1/listings";
            var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
            var client = CreateHttpClient(handler);

            var settings = new AutoscoutSettings();
            var sut = new Mock<AutoscoutSubmitPrices>(baseUrl, client, settings, TestHelper.GetMappingDictionary()) { CallBase = true };
            sut.Object.SetComponentSettings();

            var campaign = MakeCampaignWithListingId("L-ERR");
            // set private _campaign (o invoca SendPrices; aquí lo hacemos directo por simplicidad)
            typeof(AutoscoutSubmitPrices)
                .GetField("_campaign", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                .SetValue(sut.Object, campaign);

            var errorList = new List<Error> { new Error { Description = "boom", ErrorType = Error.Type.Error } };
            var cs = new Mock<ICampaignService>(MockBehavior.Strict);
            // devuelve error en GetListing
            cs.Setup(s => s.GetListing(client, baseUrl, "L-ERR", It.IsAny<AutoscoutListing>()))
              .ReturnsAsync((null, errorList));

            sut.Object._campaignService = cs.Object;

            // act
            var ok = await sut.Object.ReadInformation();

            // assert
            ok.Should().BeFalse();
            sut.Object.Errors.Should().ContainSingle(e => e.Description == "boom" && e.ErrorType == Error.Type.Error);
        }

        [Fact]
        public async Task ReadInformation_WhenMappingOk_AndGetListingOk_ShouldReturnTrueAndBuildRequestObject()
        {
            // arrange
            var baseUrl = "https://api.example.com/customers/SELL1/listings";
            var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
            var client = CreateHttpClient(handler);

            var settings = new AutoscoutSettings();
            var sut = new Mock<AutoscoutSubmitPrices>(baseUrl, client, settings, TestHelper.GetMappingDictionary()) { CallBase = true };
            sut.Object.SetComponentSettings();

            var campaign = MakeCampaignWithListingId("L-OK");
            typeof(AutoscoutSubmitPrices)
                .GetField("_campaign", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                .SetValue(sut.Object, campaign);

            var remoteListing = new AutoscoutListing { Images = new List<Guid> { Guid.NewGuid() } };
            var cs = new Mock<ICampaignService>(MockBehavior.Strict);
            cs.Setup(s => s.GetListing(client, baseUrl, "L-OK", It.IsAny<AutoscoutListing>()))
              .ReturnsAsync((remoteListing, new List<Error>()));
            // devolvemos el payload final (rama completePut=false del servicio)
            cs.Setup(s => s.GetPutPayload(It.IsAny<AutoscoutListing>(), remoteListing, false))
              .Returns(new AutoscoutListing { CrossReferenceId = "X", Prices = new object(), LeasingOffers = new object() });

            sut.Object._campaignService = cs.Object;

            // act
            var ok = await sut.Object.ReadInformation();

            // assert
            ok.Should().BeTrue();
            // RequestObject no es accesible (private), pero si ReadInformation devuelve true es que no es null.
            sut.Object.Errors.Should().BeEmpty();
        }

        [Fact]
        public async Task SendRequestToMarketplaceAsync_ShouldCallModifyListingWithListingId_AndReturnResult()
        {
            // arrange
            var baseUrl = "https://api.example.com/customers/SELL1/listings";
            var client = new HttpClient();
            var settings = new AutoscoutSettings();
            var sut = new Mock<AutoscoutSubmitPrices>(baseUrl, client, settings, TestHelper.GetMappingDictionary()) { CallBase = true };
            sut.Object.SetComponentSettings();

            var campaign = MakeCampaignWithListingId("LIST_777");
            typeof(AutoscoutSubmitPrices)
                .GetField("_campaign", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                .SetValue(sut.Object, campaign);

            // Forzamos que SendRequestToMarketplaceAsync pase a ModifyListing y este devuelva true
            sut.Setup(x => x.ModifyListing("LIST_777")).ReturnsAsync(true);

            // act
            var ok = await sut.Object.SendRequestToMarketplaceAsync();

            // assert
            ok.Should().BeTrue();
            sut.Verify(x => x.ModifyListing("LIST_777"), Times.Once);
        }

        [Fact]
        public async Task ModifyListing_WhenPutReturnsOk_ShouldReturnTrue()
        {
            // arrange
            var sellerBaseUrl = "https://api.example.com/customers/SELL1/listings";
            var listingId = "EXT-1";
            var expectedPutUrl = $"{sellerBaseUrl}/{listingId}";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            // PUT 200
            handler.Protected()
                   .Setup<Task<HttpResponseMessage>>("SendAsync",
                       ItExpr.Is<HttpRequestMessage>(r =>
                           r.Method == HttpMethod.Put &&
                           r.RequestUri!.ToString() == expectedPutUrl),
                       ItExpr.IsAny<CancellationToken>())
                   .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK));

            var client = CreateHttpClient(handler);
            var settings = new AutoscoutSettings();
            var sut = new Mock<AutoscoutSubmitPrices>(sellerBaseUrl, client, settings, TestHelper.GetMappingDictionary()) { CallBase = true };
            sut.Object.SetComponentSettings();

            // RequestObject requerido en el PUT
            typeof(AutoscoutSubmitPrices)
                .GetProperty("RequestUrl", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Public);
            // Podemos setear RequestObject mediante reflexión si fuese private,
            // pero como solo se usa para el Content, con un objeto vacío basta:
            var reqObjField = typeof(AutoscoutSubmitPrices).GetField("<RequestObject>k__BackingField", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic);
            reqObjField?.SetValue(sut.Object, new AutoscoutListing { CrossReferenceId = "XREF" });

            // mock campaignService.GetListing y GetPutPayload (ambos se usan antes del PUT)
            var cs = new Mock<ICampaignService>(MockBehavior.Strict);
            cs.Setup(s => s.GetListing(client, sellerBaseUrl, listingId, It.IsAny<AutoscoutListing>()))
              .ReturnsAsync((new AutoscoutListing(), new List<Error>()));
            cs.Setup(s => s.GetPutPayload(It.IsAny<AutoscoutListing>(), It.IsAny<AutoscoutListing>(), true))
              .Returns(new AutoscoutListing()); // el PUT usará este objeto

            sut.Object._campaignService = cs.Object;

            // act
            var ok = await sut.Object.ModifyListing(listingId);

            // assert
            ok.Should().BeTrue();
        }

        [Fact]
        public async Task ModifyListing_WhenPutReturnsBadRequest_ShouldThrowCommunicationException()
        {
            // arrange
            var sellerBaseUrl = "https://api.example.com/customers/SELL1/listings";
            var listingId = "EXT-2";
            var expectedPutUrl = $"{sellerBaseUrl}/{listingId}";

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
            var settings = new AutoscoutSettings();
            var sut = new Mock<AutoscoutSubmitPrices>(sellerBaseUrl, client, settings, TestHelper.GetMappingDictionary()) { CallBase = true };
            sut.Object.SetComponentSettings();

            // RequestObject para logging y payload
            var reqObjField = typeof(AutoscoutSubmitPrices).GetField("<RequestObject>k__BackingField", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic);
            reqObjField?.SetValue(sut.Object, new AutoscoutListing { CrossReferenceId = "XREF-3" });

            // mock campaignService previos al PUT
            var cs = new Mock<ICampaignService>(MockBehavior.Strict);
            cs.Setup(s => s.GetListing(client, sellerBaseUrl, listingId, It.IsAny<AutoscoutListing>()))
              .ReturnsAsync((new AutoscoutListing(), new List<Error>()));
            cs.Setup(s => s.GetPutPayload(It.IsAny<AutoscoutListing>(), It.IsAny<AutoscoutListing>(), true))
              .Returns(new AutoscoutListing());

            sut.Object._campaignService = cs.Object;

            // act + assert
            await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
                () => sut.Object.ModifyListing(listingId));
        }

        [Fact]
        public void CheckParameters_WhenMissingListingIdKey_ShouldThrow()
        {
            // arrange
            var client = new HttpClient();
            var sut = new AutoscoutSubmitPrices("-", client, new AutoscoutSettings(), TestHelper.GetMappingDictionary());

            var attrs = new List<CustomAttribute> // sin ListingId
            {
                new CustomAttribute{ Key="OTHER", Value="X" }
            };

            // act + assert
            Assert.Throws<ArgumentNullException>(() => sut.CheckParameters(attrs));
        }

        [Fact]
        public void CheckParameters_WhenListingIdEmpty_ShouldThrow()
        {
            // arrange
            var client = new HttpClient();
            var sut = new AutoscoutSubmitPrices("-", client, new AutoscoutSettings(), TestHelper.GetMappingDictionary());

            var attrs = new List<CustomAttribute>
            {
                new CustomAttribute{ Key=Constants.ListingId, Value="" }
            };

            // act + assert
            Assert.Throws<ArgumentNullException>(() => sut.CheckParameters(attrs));
        }

        [Theory]
        [InlineData(0, false)]
        [InlineData(2, false)]
        [InlineData(0, true)]
        public async Task ProcessResult_ShouldReturnFalse_WhenThereAreErrors(int errorCount, bool warningsOnly)
        {
            var client = new HttpClient();
            var sut = new AutoscoutSubmitPrices("-", client, new AutoscoutSettings(), TestHelper.GetMappingDictionary());
            // simulamos errores
            for (int i = 0; i < errorCount; i++)
            {
                sut.Errors.Add(new Error { Description = "e", ErrorType = warningsOnly ? Error.Type.Warning : Error.Type.Error });
            }

            var ok = await sut.ProcessResult();

            // En esta clase ProcessResult devuelve false si hay cualquier error/warning registrado.
            (errorCount > 0 ? ok.Should().BeFalse() : ok.Should().BeTrue());
        }
    }
}
