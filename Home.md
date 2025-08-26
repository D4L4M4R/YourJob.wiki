Tengo esta clase:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Net.NetworkInformation;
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
    public class AutoscoutSubmitCampaign : SubmitCampaignBase
    {
        private Campaign _campaign;
        internal IImagesService _imagesService;
        internal IModelsService _modelsService;
        internal ILeasingService _leasingService;
        private readonly IAutoscoutMapper _mapper;

        private string RequestUri { get; set; }

        private readonly UrlSettings _urlSettings;
        private readonly AutoscoutSettings _settings;

        internal AutoscoutListing RequestObject { get; set; }

        private IEnumerable<string> ErrorValidationList { get; set; } = [];
        private bool WarningsAsErrors { get; set; } = false;

        public AutoscoutSubmitCampaign(
            string url,
            UrlSettings urlSettings,
            HttpClient httpClient,
            AutoscoutSettings settings,
            MappingDictionary dictionary = null)
            : base(url, dictionary: dictionary, httpClient: httpClient)
        {
            _urlSettings = urlSettings;
            _settings = settings ?? throw new ArgumentNullException(nameof(settings));
            _mapper = new AutoscoutMapper();
            _imagesService = new ImagesService();
            _leasingService = new LeasingService();
            _modelsService = new ModelsService();
        }

        public override void SetComponentSettings()
        {
            RequestUri = _url;

            if (RequestUri.Contains("{0}"))
            {
                RequestUri = string.Format(RequestUri, _settings.SellerId);
            }
        }

        public override async Task<bool> SendCampaign(Campaign campaign)
        {
            CheckParameters(campaign);
            _campaign = campaign;

            SetComponentSettings();

            return await ReadInformation().ConfigureAwait(false)
                && await SendRequestToMarketplaceAsync().ConfigureAwait(false)
                && await ProcessResult().ConfigureAwait(false);
        }

        private static void CheckParameters(Campaign campaign)
        {
            if (campaign?.I18NItems == null || campaign.I18NItems.Count == 0 || campaign.I18NItems[0].Car == null)
            {
                throw new ArgumentNullException(nameof(campaign));
            }
        }

        internal bool ApplyDictionary(bool manualMapping, Campaign campaign, params FieldType[] fieldArray)
        {
            var keepOriginalValues = true;

            var warningsMainFields = ApplyingDictionary(
                campaign,
                keepOriginalValues,
                fieldArray
               );
            ProcessWarningsMaintenance(campaign);
            ProcessWarnings(warningsMainFields);
            if (manualMapping)
            {
                ManualMapping(campaign);
            }
            //With warnings we don't continue
            return !(WarningsAsErrors && warningsMainFields.Any());
        }

        /// <summary>
		/// Map models?
		/// </summary>
		/// <param name="campaign"></param>
		internal virtual protected void ManualMapping(Campaign campaign)
        {
            //TODO:: Call API to get models and store in cache?
            var model = campaign.I18NItems.FirstOrDefault().Car.ModelName;
            switch (model)
            {
                case "-":
                    break;

            }
        }

        private void ProcessWarnings(List<string> warnings)
        {
            if (warnings.Any())
            {
                foreach (var w in warnings)
                {
                    Errors.Add(new Error()
                    {
                        Description = w,
                        ErrorType = Error.Type.Warning
                    });
                }
            }
        }

        /// <summary>
        /// Generate warnings if some maintenance with zero was sent
        /// </summary>
        internal void ProcessWarningsMaintenance(Campaign campaign)
        {
            var car = campaign?.I18NItems?.FirstOrDefault()?.Car;
            var maintenance = car?.ConditionMaintenanceInfo?.MaintenanceInfo;
            if (maintenance != null)
            {
                var maintenanceWithZeroMileage = maintenance.Where(p => p.Mileage <= 0).ToList();
                maintenanceWithZeroMileage.ForEach(p => Errors.Add(new Error()
                {
                    Description = $"Wrong maintenance mileage. {p.Supplier} - {p.DateIn}",
                    ErrorType = Error.Type.Warning
                }));
            }

        }

        private string GetAttribute(string name, IEnumerable<PartnerCommunicator.Abstractions.Models.CustomAttribute> attributes)
            => attributes
                ?.FirstOrDefault(a => string.Equals(a.Key, name, StringComparison.InvariantCultureIgnoreCase))
                ?.Value ?? string.Empty;

        public override async Task<bool> ReadInformation()
        {
            //Map only the ones needed
            var result = ApplyDictionary(true, _campaign,
                FieldType.body_style,
                FieldType.brand,
                FieldType.color_map,
                FieldType.currency,
                FieldType.drive_system,
                FieldType.environmentalDescription,
                FieldType.fuel_type,
                FieldType.interior_color_map,
                FieldType.offering_condition,
                FieldType.offering_subcondition,
                FieldType.transmission_type
                );

            if (!result)
            {
                return false;
            }

            var models = await CallAutoScoutToGetModels(_campaign.I18NItems[0].Car.Brand);

            RequestObject = _mapper.ToAutoscoutListing(_campaign, models);
            if (ErrorValidationList.Any())
            {
                foreach (var e in ErrorValidationList)
                {
                    Errors.Add(new Error
                    {
                        Description = e,
                        ErrorType = WarningsAsErrors ? Error.Type.Error : Error.Type.Warning
                    });
                }
                return false;
            }

            return true;
        }

        internal protected virtual async Task<List<Model>> CallAutoScoutToGetModels(string brand)
        {
            var (brandsWithModels, errors) = await _modelsService.GetModels(_httpClient, RequestUri, brand);

            //if (errors.Any()) Errors.AddRange(errors);

            if (brandsWithModels.Count == 0)
            {
                return [];
            }
            else
            {
                return brandsWithModels.First().Models;
            }
        }

        public override async Task<bool> SendRequestToMarketplaceAsync()
        {
            bool result = false;

            if (RequestObject == null || ErrorValidationList.Any())
            {
                return await Task.FromResult(false);
            }

            (bool needModification, string listingId) = await SendListing(_campaign, RequestObject);
            if (needModification)
            {
                result = await ModifyListing(listingId);
            }
            else
            {
                result = !string.IsNullOrWhiteSpace(listingId);
            }

            return result;
        }

        internal protected virtual async Task<bool> ModifyListing(string listingId)
        {
            var requestUri = $"{RequestUri}/{listingId}";
            var (listingImages, errors) = await _imagesService.GetListingImages(_httpClient, requestUri, listingId, RequestObject);

            if (errors?.Count > 0)
            {
                Errors.AddRange(errors);
                return false;
            }

            RequestObject.Images = listingImages;

            var requestModificationUri = $"{RequestUri}/{listingId}";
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
                WriteLog(RequestObject?.CrossReferenceId, "ERROR Sending Autoscout campaign", $"Calling {RequestUri} to SubmitCampaign", exceptionMessage: JsonConvert.SerializeObject(ex));
                throw new CommunicationException(HttpStatusCode.InternalServerError, $"Error calling {RequestUri}", $"Error sending put {RequestUri} " + ex.Message);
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

        /// <summary>
		/// Return the listing from the response
		/// If the response when we are creating the adv is 303
		/// </summary>
		/// <returns>Returns if the operation needs modification</returns>
		/// <exception cref="CommunicationException"></exception>
		internal protected virtual async Task<(bool, string)> SendListing(Campaign campaign, AutoscoutListing requestObject)
        {
            var carData = campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);
            if (!string.IsNullOrWhiteSpace(listingId))
            {
                return (true, listingId);
            }

            var (images, errors) = await ManageImages(ExternalId, carData, _campaign);

            ///TODO: When some image does not have the correct extension, continue or treat as error?
            if (errors.Count > 0)
            {
                Errors.AddRange(errors);
                return (false, null);
            }

            if (images != null)
            {
                requestObject.Images = images;
            }

            HttpResponseMessage httpResponse = await DoCreateCall(campaign, requestObject);

            //Already exists so we need to modify
            if (httpResponse.IsSuccessStatusCode)
            {
                try
                {
                    listingId = (httpResponse.ContentAsType<dynamic>()).id;
                }
                catch (Exception ex)
                {
                    WriteLog(RequestObject?.CrossReferenceId, "Sending sending campaign", $"ExternalID:{ExternalId} after SubmitingCampaign", exceptionMessage: $"{ex.Message} - httpResponse couldn't be processed to get the id with a successcode {httpResponse.StatusCode}");
                }

                if (string.IsNullOrWhiteSpace(listingId))
                {
                    WriteLog(requestObject?.CrossReferenceId, "ERROR sending campaign", $"Calling {RequestUri} to SubmitCampaign no id available");
                    throw new CommunicationException(httpResponse.StatusCode, $"Error calling {RequestUri} no id was gotten", $"Error sending put {RequestUri}");
                }
                ExternalId = listingId;
                return (false, listingId);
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
                        return (false, null);
                    default:
                        throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {requestObject?.CrossReferenceId}");
                }
            }
            throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {_url} with campaignId {requestObject?.CrossReferenceId}");
        }

        internal protected virtual async Task<(List<Guid>, List<Error>)> ManageImages(string id, Car car, Campaign campaignParam)
        {
            var images = _mapper.GetImages(car);
            var results = await _imagesService.SendImages(_httpClient, campaignParam.CampaignId, _settings.SellerId, id, _urlSettings.SubmitImagesUrl, images);

            return results;
        }

        internal protected virtual async Task<bool> ManagePricings(string id, Campaign campaignParam)
        {
            var leasing = _mapper.GetPricings(campaignParam, _settings.Lender);
            var (resultPricing, responsePricing) = await _leasingService.SendLeasingPricing(_httpClient, campaignParam.CampaignId, _settings.SellerId, id, _urlSettings.SubmitPricesUrl, leasing);

            if (!resultPricing)
            {
                if (!responsePricing.IsSuccessStatusCode)
                {
                    switch (responsePricing.StatusCode)
                    {
                        case HttpStatusCode.BadRequest:
                            var content = responsePricing.ContentAsJson();
                            Errors.Add(new Error()
                            {
                                Description = content,
                                ErrorType = Error.Type.Warning
                            });
                            break;
                        default:
                            Errors.Add(new Error()
                            {
                                Description = $"The leasing pricing for the ad {id}, campaign {campaignParam.CampaignId} cannot be sent StatusCode:{responsePricing.StatusCode}",
                                ErrorType = Error.Type.Warning
                            });
                            break;
                    }
                    return false;
                }
                return false;
            }
            return true;
        }

        internal virtual protected async Task<HttpResponseMessage> DoCreateCall(Campaign campaign, AutoscoutListing listing)
        {
            HttpResponseMessage httpResponse;
            try
            {
                var request = new HttpRequestMessage(HttpMethod.Post, RequestUri)
                {
                    Content = JsonContent.Create(listing)
                };
                request.Headers.Add(Constants.XMobileInsertionRequestId, campaign.CampaignId);
                httpResponse = await _httpClient.SendAsync(request);
            }
            catch (Exception ex)
            {
                WriteLog(listing?.CrossReferenceId, "ERROR Sending Autoscout campaign", $"Calling {RequestUri} to SubmitCampaign", exceptionMessage: JsonConvert.SerializeObject(ex));
                throw new CommunicationException(HttpStatusCode.InternalServerError, $"Error calling {RequestUri}", $"Error sending put {RequestUri} " + ex.Message);
            }

            return httpResponse;
        }

        public override async Task<bool> ProcessResult()
        {
            return WarningsAsErrors
                ? Errors?.Count > 0
                    ? await Task.FromResult(false)
                    : await Task.FromResult(true)
                : Errors?.Count(p => p.ErrorType == Error.Type.Error) > 0
                   ? await Task.FromResult(false)
                   : await Task.FromResult(true);
        }
    }
}


Y ya tengo estos tests que funcionan correctamente:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using AutoFixture;
using FluentAssertions;
using Moq;
using Omega.Business.Validation;
using PartnerCommunicator.Abstractions.Enums;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class AutoscoutSubmitCampaignTests_L0 : BaseTest
    {
        internal Fixture _fixture;
        private readonly AutoscoutSubmitCampaign createCampaignOperation;

        public AutoscoutSubmitCampaignTests_L0()
        {
            _fixture = new Fixture();
            createCampaignOperation = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitCampaign>(OperationTypeEnum.SubmitCampaign, _httpClient);
        }

        [Fact]
        public void ApplyDictionary_WithACampaign_ShouldApplyCorrectly()
        {
            var campaign = TestHelper.FillCampaign("myCampaign");
            var applyDictionaryResult = ApplyDictionaryResult(campaign, false);

            //assert
            applyDictionaryResult.Should().BeTrue();
            campaign.I18NItems.FirstOrDefault().Car.Brand.Should().Be(TestHelper.MAPPED_BRAND);
            campaign.I18NItems.FirstOrDefault().Car.ColorMap.Should().Be(TestHelper.MAPPED_COLOR);
            campaign.I18NItems.FirstOrDefault().Car.InteriorColor.Should().Be(TestHelper.MAPPED_INTERIOR_COLOR);
            campaign.I18NItems.FirstOrDefault().Car.DriveSystem.Should().Be(TestHelper.MAPPED_DRIVE_SYSTEM);
            campaign.I18NItems.FirstOrDefault().Car.EnvironmentalDescription.Should().Be(TestHelper.MAPPED_ENVIRONMENTAL_DESCRIPTION);
            campaign.I18NItems.FirstOrDefault().Car.FuelType.Should().Be(TestHelper.MAPPED_FUEL);
            campaign.I18NItems.FirstOrDefault().Car.TransmissionType.Should().Be(TestHelper.MAPPED_TRANSMISSION);
            campaign.Currency.Should().Be(TestHelper.MAPPED_CURRENCY);
        }

        [Fact]
        public void ApplyDictionary_WithNoManualMappingSet_ShouldNotUseManualMappingMethod()
        {
            //arrange
            var autoscoutSubmitCampaign = new Mock<AutoscoutSubmitCampaign>("-", new UrlSettings(), new HttpClient(), new AutoscoutSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            //act
            autoscoutSubmitCampaign.Object.ApplyDictionary(false, campaign, FieldType.body_style);

            //assert
            autoscoutSubmitCampaign.Verify(p => p.ManualMapping(It.IsAny<Campaign>()), Times.Never);

            //act
            autoscoutSubmitCampaign.Object.ApplyDictionary(true, campaign, FieldType.body_style);

            //assert
            autoscoutSubmitCampaign.Verify(p => p.ManualMapping(It.IsAny<Campaign>()), Times.Once);
        }

        [Fact]
        public async Task ReadInformation_WhenApplyDictionaryAndCallAutoScoutToGetModelsAreOK_ReturnTrue()
        {
            //arrange
            var sut = new Mock<AutoscoutSubmitCampaign>("-", new UrlSettings(), new HttpClient(), new AutoscoutSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            //we set private _campaign value
            typeof(AutoscoutSubmitCampaign)
                .GetField("_campaign", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
                .SetValue(sut.Object, campaign);

            sut.Setup(x => x.CallAutoScoutToGetModels(It.IsAny<string>())).ReturnsAsync(TestHelper.FillModels());

            //act
            var result = await sut.Object.ReadInformation();

            //assert
            result.Should().BeTrue();
            sut.Object.Errors.Should().BeEmpty();
        }

        [Theory]
        [InlineData(false, true)]
        [InlineData(true, true)]
        public async Task SendCampaign_WithExistingListing_ShouldCallModify(bool needsModification, bool expectedResult)
        {
            //arrange
            var mockService = new Mock<IImagesService>(MockBehavior.Strict);
            mockService.Setup(p => p.SendImages(It.IsAny<HttpClient>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<IEnumerable<Uri>>())).ReturnsAsync((new List<Guid> { Guid.NewGuid(), Guid.NewGuid() }, new List<Error>()));

            //var mockServiceLeasing = new Mock<ILeasingService>(MockBehavior.Strict);
            //mockServiceLeasing.Setup(p => p.SendLeasingPricing(It.IsAny<HttpClient>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Leasing>())).ReturnsAsync((true, new HttpResponseMessage()));

            var submitCampaignMocked = new Mock<AutoscoutSubmitCampaign>("-", new UrlSettings(), new HttpClient(), new AutoscoutSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };

            var campaign = TestHelper.FillCampaign("myCampaign");

            submitCampaignMocked.Setup(x => x.CallAutoScoutToGetModels(It.IsAny<string>())).ReturnsAsync(TestHelper.FillModels());

            var externalId = "ext1234";

            submitCampaignMocked.Setup(p => p.SendListing(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>())).ReturnsAsync((needsModification, externalId));
            submitCampaignMocked.Setup(p => p.ModifyListing(It.IsAny<string>())).ReturnsAsync(true);

            submitCampaignMocked.Object._imagesService = mockService.Object;
            //submitCampaignMocked.Object._leasingService = mockServiceLeasing.Object;

            //act
            var result = await submitCampaignMocked.Object.SendCampaign(campaign);

            //assert
            submitCampaignMocked.Verify(p => p.ReadInformation(), Times.Once);
            submitCampaignMocked.Verify(p => p.SendRequestToMarketplaceAsync(), Times.Once);

            submitCampaignMocked.Verify(p => p.SendListing(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()), Times.Once);

            if (needsModification)
            {
                submitCampaignMocked.Verify(p => p.ModifyListing(It.Is<string>(v => v == externalId)), Times.Once, "ModifyListing was called with the externalId returned by the add");
            }
            else
            {
                submitCampaignMocked.Verify(p => p.ProcessResult(), Times.Once);
                submitCampaignMocked.Verify(p => p.ModifyListing(It.IsAny<string>()), Times.Never, "ModifyListing wasn't called no modification was needed");
            }

            result.Should().Be(expectedResult);
        }

        //SendListing

        //ModifyListing

        private bool ApplyDictionaryResult(Campaign campaign, bool manualMapping)
        {
            var applyDictionaryResult = createCampaignOperation.ApplyDictionary(manualMapping, campaign, FieldType.body_style,
                FieldType.brand,
                FieldType.color_map,
                FieldType.currency,
                FieldType.drive_system,
                FieldType.environmentalDescription,
                FieldType.fuel_type,
                FieldType.interior_color_map,
                FieldType.offering_condition,
                FieldType.offering_subcondition,
                FieldType.transmission_type);

            return applyDictionaryResult;
        }
    }
}


Necesito tests para los métodos SendListing y ModifyListing siguiendo el mismo patrón que los que ya hay