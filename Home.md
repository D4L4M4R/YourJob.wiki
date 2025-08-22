Tengo esto:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Mapper;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using Newtonsoft.Json;
using Omega.Business.Validation;
using PartnerCommunicator.Abstractions.Exceptions;
using PartnerCommunicator.Abstractions.Extensions;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Operations;
using PartnerCommunicator.Abstractions.Settings;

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

            RequestObject = _mapper.ToAutoscoutListing(_campaign, []);

            return Task.FromResult(_images?.Count() > 0);
        }

        public override async Task<bool> SendRequestToMarketplaceAsync()
        {
            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);

            var images = await ManageImages(listingId, carData, _campaign);
            if (images != null && !images.Values.Contains(Guid.Empty))
            {
                RequestObject.Images = images.Values.ToList();
            }

            return await DoPatchCall(images.Values.ToList(), listingId);
        }

        internal protected virtual async Task<bool> DoPatchCall(List<Guid> images, string listingId)
        {
            AutoscoutListingBase requestObject = new();
            requestObject.Images = images;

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

        internal protected virtual async Task<Dictionary<string, Guid>> ManageImages(string id, Car car, Campaign campaignParam)
        {
            var images = _mapper.GetImages(car);
            var result = await _imagesService.SendImages(_httpClient, campaignParam.CampaignId, _settings.SellerId, id, _urlSettings.SubmitImagesUrl, images);

            return result;
        }

        internal protected virtual async Task<bool> ModifyListing(string listingId)
        {
            var requestModificationUri = $"{RequestUrl}/{listingId}";
            HttpResponseMessage httpResponse = null;
            try
            {
                var request = new HttpRequestMessage(HttpMethod.Put, requestModificationUri)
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

            //Already exists so we need to modify
            if (httpResponse.IsSuccessStatusCode)
            {
                return true;
            }
            else
            {
                switch (httpResponse.StatusCode)
                {
                    case HttpStatusCode.BadRequest:
                        var errorArray = await httpResponse.Content.ReadAsStringAsync();

                        try
                        {
                            var errorObject = System.Text.Json.JsonSerializer.Deserialize<AutoscoutErrorResponse>(errorArray);
                            var errorMessages = errorObject.Errors.Select(error =>
                            {
                                return $"{error.Code} -> {error.Message}";
                            });

                            foreach (var e in errorMessages)
                            {
                                Errors.Add(new Error()
                                {
                                    Description = e,
                                    ErrorType = Error.Type.Error
                                });
                            }
                        }
                        catch
                        {
                            var content = httpResponse.ContentAsJson();
                            Errors.Add(new Error()
                            {
                                Description = content,
                                ErrorType = Error.Type.Error
                            });
                        }
                        throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {RequestObject?.CrossReferenceId}");
                }
            }
            throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {RequestObject?.CrossReferenceId}");
        }

        public override void SetComponentSettings()
        {
            RequestUrl = _url;
        }

        internal void CheckParameters(List<CustomAttribute> customAttributes)
        {
            if (!customAttributes.Any(c => c.Key == Constants.ListingId))
                throw new ArgumentNullException(nameof(Constants.ListingId));

            var advId = GetAttribute(Constants.ListingId, customAttributes);
            if (string.IsNullOrWhiteSpace(advId))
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

using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http.Headers;
using System.Net.Http;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using PartnerCommunicator.Abstractions.Exceptions;
using System.Net;
using System.Reflection.Metadata;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ImagesService : IImagesService
    {
        public async Task<(List<Guid>, List<PartnerCommunicator.Abstractions.Models.Error>)> GetListingImages(HttpClient client, string baseUrl, string listingId, AutoscoutListing requestObject)
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (string.IsNullOrEmpty(listingId)) throw new ArgumentNullException(nameof(listingId));
            if (requestObject is null) throw new ArgumentNullException(nameof(requestObject));
            if (client is null) throw new ArgumentNullException(nameof(client));

            List<PartnerCommunicator.Abstractions.Models.Error> errors = new();

            var requestUri = $"{baseUrl}/{listingId}";
            HttpResponseMessage httpResponse = null;
            try
            {
                httpResponse = await client.GetAsync(requestUri);
            }
            catch (Exception ex)
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = ex.Message,
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });

                return ([], errors);
            }

            if (httpResponse.IsSuccessStatusCode)
            {
                var responseString = await httpResponse.Content.ReadAsStringAsync();

                AutoscoutListing autoscoutListing = new();

                try
                {
                    autoscoutListing = System.Text.Json.JsonSerializer.Deserialize<AutoscoutListing>(responseString);
                }
                catch (Exception ex)
                {
                    errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                    {
                        Description = ex.Message,
                        ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                    });
                }

                return (autoscoutListing?.Images ?? [], errors);
            }
            else
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = httpResponse.StatusCode.ToString(),
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });
            }

            return ([], errors);
        }

        public async Task<Dictionary<string, Guid>> SendImages(HttpClient client, string campaignId, string sellerId, string listingId, string baseUrl, IEnumerable<Uri> imageUris)
        {
            Dictionary<string, Guid> imagesIds = new Dictionary<string, Guid>();


            if (imageUris?.Count() == 0)
            {
                return null;
            }
            ArgumentNullException.ThrowIfNull(client);

            if (string.IsNullOrWhiteSpace(campaignId))
            {
                throw new ArgumentException($"'{nameof(campaignId)}' cannot be null or whitespace.", nameof(campaignId));
            }

            if (string.IsNullOrWhiteSpace(sellerId))
            {
                throw new ArgumentException($"'{nameof(sellerId)}' cannot be null or whitespace.", nameof(sellerId));
            }
            client.DefaultRequestHeaders.Add("X-Autoscout-Insertion-Request-Id", campaignId);

            using var provider = new ImagesProvider();
            var data = provider.ConvertUrisToStream(imageUris);

            await foreach (var d in data)
            {
                var imageContent = new MultipartFormDataContent();
                var streamContent = new StreamContent(d.data);
                streamContent.Headers.ContentType = new MediaTypeHeaderValue("image/jpeg");
                imageContent.Add(streamContent, "file", d.fileName);

                var requestUri = baseUrl;
                if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
                {
                    requestUri = string.Format(requestUri, sellerId, listingId);
                }

                var imageResponse = await client.PostAsync(requestUri, imageContent);
                if (!imageResponse.IsSuccessStatusCode)
                {
                    imagesIds.Add(d.fileName, Guid.Empty);
                }
                else
                {
                    var json = await imageResponse.Content.ReadAsStringAsync();
                    var img = System.Text.Json.JsonSerializer.Deserialize<Image>(json);

                    imagesIds.Add(d.fileName, img.Id);
                }
            }

            return imagesIds;
        }
    }
}

Y estos tests:

using FluentAssertions;
using Moq;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using System;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class AutoscoutSubmitImagesTests : BaseTest
    {
        public AutoscoutSubmitImagesTests() : base()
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
        public async Task DoPatchCall()
        {

        }

        [Fact]
        public async Task ManageImages()
        {

        }

        [Fact]
        public async Task ModifyListing()
        {

        }
    }
}

