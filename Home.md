Tengo esto:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Mapper;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using Newtonsoft.Json;
using Omega.Business.Validation;
using PartnerCommunicator.Abstractions.Exceptions;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Operations;
using PartnerCommunicator.Abstractions.Settings;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout
{
    public class AutoscoutSubmitImages : SubmitImagesBase
    {
        private readonly AutoscoutSettings _settings;
        private readonly UrlSettings _urlSettings;
        internal Campaign _campaign;
        internal IImagesService _imagesService;
        private readonly IAutoscoutMapper _mapper;
        private IEnumerable<Uri> _images;

        private AutoscoutListing RequestObject { get; set; }

        public AutoscoutSubmitImages(string url, HttpClient httpClient, AutoscoutSettings settings, UrlSettings urlSettings, MappingDictionary dictionary = null)
            : base(url, dictionary: dictionary, httpClient: httpClient)
        {
            _settings = settings;
            _urlSettings = urlSettings;
            _mapper = new AutoscoutMapper();
            _imagesService = new ImagesService();
        }


        public override async Task<bool> SendImages(Campaign campaign)
        {
            CheckParameters(campaign.I18NItems?.FirstOrDefault()?.Car?.CustomAttributes);

            _campaign = campaign;

            SetComponentSettings();

            return await ReadInformation().ConfigureAwait(false)
                && await SendRequestToMarketplaceAsync().ConfigureAwait(false)
                && await ProcessResult().ConfigureAwait(false);
        }

        public override async Task<bool> ProcessResult()
        {
            return Errors?.Count(p => p.ErrorType == Error.Type.Error) > 0
                   ? await Task.FromResult(false)
                   : await Task.FromResult(true);
        }

        public override Task<bool> ReadInformation()
        {
            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);
            _images = _mapper.GetImages(carData);
            if (!(_images?.Count() > 0))
            {
                Errors.Add(new Error()
                {
                    Description = $"The images for the listing {listingId}, campaign {_campaign.CampaignId} cannot be found",
                    ErrorType = Error.Type.Error
                });
            }

            (RequestObject, var errors) = _mapper.ToAutoscoutListing(_campaign, []);

            return Task.FromResult(_images?.Count() > 0);
        }

        public override async Task<bool> SendRequestToMarketplaceAsync()
        {
            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);

            var (images, errors) = await ManageImages(listingId, carData, _campaign);

            if (errors.Count > 0)
            {
                Errors.AddRange(errors);
                return false;
            }

            return await DoPatchCall(images, listingId);
        }

        internal protected virtual async Task<bool> DoPatchCall(List<Guid> images, string listingId)
        {
            if (string.IsNullOrEmpty(listingId)) throw new ArgumentNullException(nameof(listingId));

            AutoscoutListingBase requestObject = new()
            {
                Images = images
            };

            var requestModificationUri = $"{RequestUrl}/customers/{_settings.SellerId}/listings/{listingId}";
            HttpResponseMessage httpResponse = null;
            try
            {
                var request = new HttpRequestMessage(HttpMethod.Patch, requestModificationUri)
                {
                    Content = JsonContent.Create(RequestObject)
                };
                httpResponse = await _httpClient.SendAsync(request);
            }
            catch (Exception ex)
            {
                WriteLog(RequestObject?.CrossReferenceId, "ERROR Sending Autoscout campaign", $"Calling {RequestUrl} to SubmitCampaign", exceptionMessage: JsonConvert.SerializeObject(ex));
                throw new CommunicationException(HttpStatusCode.InternalServerError, $"Error calling {RequestUrl}", $"Error sending put {RequestUrl} " + ex.Message);
            }

            if (!httpResponse.IsSuccessStatusCode)
            {
                throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {RequestObject?.CrossReferenceId}");
            }

            return true;
        }

        internal protected virtual async Task<(List<Guid>, List<Error>)> ManageImages(string id, Car car, Campaign campaignParam)
        {
            var images = _mapper.GetImages(car);
            var results = await _imagesService.SendImages(_httpClient, campaignParam.CampaignId, _settings.SellerId, id, _urlSettings.SubmitImagesUrl, images);

            return results;
        }

        public override void SetComponentSettings()
        {
            RequestUrl = _url;
        }

        internal void CheckParameters(List<CustomAttribute> customAttributes)
        {
            if (!customAttributes.Any(c => c.Key == Constants.ListingId))
                throw new ArgumentNullException(nameof(Constants.ListingId));

            var listingId = GetAttribute(Constants.ListingId, customAttributes);
            if (string.IsNullOrWhiteSpace(listingId))
            {
                throw new ArgumentNullException(nameof(Constants.ListingId));
            }
        }
        private string GetAttribute(string name, IEnumerable<CustomAttribute> attributes)
            => attributes
                ?.FirstOrDefault(a => string.Equals(a.Key, name, StringComparison.InvariantCultureIgnoreCase))
                ?.Value ?? string.Empty;
    }
}


Necesito cubrir el método SendRequestToMarketplaceAsync

y esto es lo que tengo:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using Moq;
using Moq.Protected;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class AutoscoutSubmitImagesTests_L0 : BaseTest
    {
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock) => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

        public AutoscoutSubmitImagesTests_L0() : base()
        {

        }

        [Fact]
        public async Task ReadInformation_WhenCampaignHasImages_ShouldReturnTrueAndHaveNoErrors()
        {
            //arrange
            var autoscoutSubmitImages = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            autoscoutSubmitImages.Object._campaign = campaign;

            //act
            var result = await autoscoutSubmitImages.Object.ReadInformation();

            // assert
            result.Should().BeTrue("campaign contains at least one image (Images or OtherImages)");
            autoscoutSubmitImages.Object.Errors.Should().BeEmpty("no errors should be registered when images exist");
        }

        [Fact]
        public async Task ReadInformation_WhenCampaignHasNoImages_ShouldReturnFalseAndAddOneError()
        {
            // arrange
            var sut = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            // remove images explicitly to simulate 'no images' scenario
            var car = campaign.I18NItems.First().Car;
            car.Images = null;
            car.OtherImages = null;

            sut.Object._campaign = campaign;

            // act
            var result = await sut.Object.ReadInformation();

            // assert
            result.Should().BeFalse("no images were provided in the campaign (both Images and OtherImages are null)");
            sut.Object.Errors.Should().HaveCount(1, "one error should be added when no images exist");
            sut.Object.Errors.First().ErrorType.Should().Be(Error.Type.Error);
        }

        [Fact]
        public async Task DoPatchCall_WhenSuccessResponse_ShouldReturnTrue()
        {
            //arrange
            var sellerId = "SELLER_1";
            var listingId = "LIST_99";
            var baseUrl = "https://api.example.com";
            List<Guid> images = [Guid.NewGuid(), Guid.NewGuid()];

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock.Protected()
                .Setup<Task<HttpResponseMessage>>(
                    "SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Patch &&
                        req.RequestUri!.ToString() == $"{baseUrl}/customers/{sellerId}/listings/{listingId}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK))
                .Verifiable();

            var client = new HttpClient(handlerMock.Object);
            var settings = new AutoscoutSettings { SellerId = sellerId };
            var urlSettings = new UrlSettings();

            var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, settings, urlSettings, TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };

            sut.Object.SetComponentSettings();

            //act
            var result = await sut.Object.DoPatchCall(images, listingId);

            //assert
            Assert.True(result);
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
                async () => await sut.Object.DoPatchCall([], listingId));
        }

        [Fact]
        public async Task ManageImages_ShouldCallServiceWithSellerIdAndUrl_AndReturnGuids()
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
            (List<Guid>, List<Error>) returned = (
            [
                Guid.NewGuid(),
                Guid.NewGuid()
            ],
            []);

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

            var car = new Car();

            // act
            var result = await sut.Object.ManageImages(listingId, car, campaign);

            // assert
            result.Should().NotBeNull();
            result.Item1.Should().NotBeNull();
            result.Item1.Should().HaveCount(2);
            result.Item2.Should().BeEmpty();
            result.Item1.Should().BeEquivalentTo(returned.Item1);
            imagesServiceMock.Verify(s => s.SendImages(
                It.IsAny<HttpClient>(),
                campaign.CampaignId,
                sellerId,
                listingId,
                expectedUrl,
                It.IsAny<IEnumerable<Uri>>()), Times.Once);
        }
    }
}

