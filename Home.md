Tengo esta clase:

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

            RequestObject = _mapper.ToAutoscoutListing(_campaign);

            return Task.FromResult(_images?.Count() > 0);
        }

        public override async Task<bool> SendRequestToMarketplaceAsync()
        {
            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);
            var requestUri = $"{RequestUrl}/{listingId}";
            var listingImages = await _imagesService.GetListingImages(_httpClient, requestUri, listingId, RequestObject);

            //  _images SON LAS DE OMEGA
            //  listingImages SON LAS DE AUTOSCOUT

            var images = await ManageImages(listingId, carData, _campaign);
            if (images != null && !images.Values.Contains(Guid.Empty))
            {
                RequestObject.Images = images.Values.ToList();
            }

            //CÓMO ACTUALIZO LAS IMÁGENES?
            // 1.- RECUPERO EL LISTING CON LAS IMÁGENES
            // 2.- CÓMO ACTUALIZO LAS QUE QUIERO?
            // 3.- LLAMO A ManageImages PARA ACTUALIZARLAS
            // 4.- ACTUALIZAMOS EL LISTING

            return await ModifyListing(listingId); //LLAMAR A UN LISTING SERVICE CON ESTA FUNCIÓN???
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
                WriteLog(RequestObject?.Hsn, "ERROR Sending Autoscout campaign", $"Calling {RequestUrl} to SubmitCampaign", exceptionMessage: JsonConvert.SerializeObject(ex));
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
                                var args = string.Join(", ", error.Args.Select(arg => $"{arg.Key}:{arg.Value}"));
                                return $"{error.Key} -> {args}";
                            });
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
                        throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {RequestObject?.Hsn}");
                }
            }
            throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {RequestObject?.Hsn}");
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



Y necesito hacer un test L0 del método ReadInformation.
Esto es lo que tengo. Me ayudas a rellenarlo?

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
        public void Test1()
        {
            //arrange
            var autoscoutSubmitImages = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            //act
            autoscoutSubmitImages.Object.ReadInformation();

            //assert
        }
    }
}

