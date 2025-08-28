Tengo esto:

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
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout
{
    public class AutoscoutSubmitCampaign : SubmitCampaignBase
    {
        private Campaign _campaign;
        internal ICampaignService _campaignService;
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
            _campaignService = new CampaignService();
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

        internal virtual string GetAttribute(string name, IEnumerable<PartnerCommunicator.Abstractions.Models.CustomAttribute> attributes)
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

            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);
            ExternalId = listingId;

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

            if (errors.Count != 0)
            {
                Errors.AddRange(errors);

                foreach (var error in errors)
                {
                    WriteLog(RequestObject?.CrossReferenceId, "ERROR getting models", $"ExternalID:{ExternalId} after GetMakes", exceptionMessage: $"{error.Description}.");
                }
            }

            if (brandsWithModels.Count == 0)
            {
                return [];
            }
            else
            {
                return brandsWithModels.Find(x => x.Name == brand)?.Models;
            }
        }

        public override async Task<bool> SendRequestToMarketplaceAsync()
        {
            bool result = false;

            if (RequestObject == null || ErrorValidationList.Any())
            {
                return await Task.FromResult(false);
            }

            if (!string.IsNullOrEmpty(ExternalId))
            {
                result = await ModifyListing(ExternalId);
            }
            else
            {
                result = await SendListing(_campaign, RequestObject);
            }

            return result;
        }

        internal protected virtual async Task<bool> ModifyListing(string listingId)
        {
            var requestUri = $"{RequestUri}/{listingId}";
            var (listing, errors) = await _campaignService.GetListing(_httpClient, requestUri, listingId, RequestObject);

            if (errors?.Count > 0)
            {
                Errors.AddRange(errors);
                return false;
            }

            RequestObject = _campaignService.GetPutPayload(RequestObject, listing, true);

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
		internal protected virtual async Task<bool> SendListing(Campaign campaign, AutoscoutListing requestObject)
        {
            var carData = campaign.I18NItems?.FirstOrDefault().Car;

            var (images, errors) = await ManageImages(ExternalId, carData, _campaign);

            if (errors.Count > 0)
            {
                Errors.AddRange(errors);
                return false;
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
                    ExternalId = (httpResponse.ContentAsType<dynamic>()).id;
                }
                catch (Exception ex)
                {
                    WriteLog(RequestObject?.CrossReferenceId, "ERROR sending campaign", $"ExternalID:{ExternalId} after SubmitingCampaign", exceptionMessage: $"{ex.Message} - httpResponse couldn't be processed to get the id with a successcode {httpResponse.StatusCode}");
                }

                if (string.IsNullOrWhiteSpace(ExternalId))
                {
                    WriteLog(requestObject?.CrossReferenceId, "ERROR sending campaign", $"Calling {RequestUri} to SubmitCampaign no id available");
                    throw new CommunicationException(httpResponse.StatusCode, $"Error calling {RequestUri} no id was gotten", $"Error sending put {RequestUri}");
                }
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
                        return false;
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


Y estoy haciendo este test:

private readonly AutoscoutSubmitCampaign createCampaignOperation;

private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock)
    => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

public AutoscoutSubmitCampaignTests_L0()
{
    _fixture = new Fixture();
    createCampaignOperation = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitCampaign>(OperationTypeEnum.SubmitCampaign, _httpClient);
}


        [InlineData("ext1234", true)]
        [InlineData("", true)]
        public async Task SendCampaign_WithExistingListing_ShouldCallModify(string externalId, bool expectedResult)
        {
            //arrange
            var mockService = new Mock<IImagesService>(MockBehavior.Strict);
            mockService.Setup(p => p.SendImages(It.IsAny<HttpClient>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<IEnumerable<Uri>>())).ReturnsAsync(([Guid.NewGuid(), Guid.NewGuid()], []));

            var submitCampaignMocked = new Mock<AutoscoutSubmitCampaign>("-", new UrlSettings(), new HttpClient(), new AutoscoutSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };

            var campaign = TestHelper.FillCampaign("myCampaign");

            submitCampaignMocked.Setup(x => x.CallAutoScoutToGetModels(It.IsAny<string>())).ReturnsAsync(TestHelper.FillModels());

            submitCampaignMocked.Setup(p => p.SendListing(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>())).ReturnsAsync(true);
            submitCampaignMocked.Setup(p => p.ModifyListing(It.IsAny<string>())).ReturnsAsync(true);

            submitCampaignMocked.Object._imagesService = mockService.Object;

            //act
            var result = await submitCampaignMocked.Object.SendCampaign(campaign);

            //assert
            submitCampaignMocked.Verify(p => p.ReadInformation(), Times.Once);
            submitCampaignMocked.Verify(p => p.SendRequestToMarketplaceAsync(), Times.Once);

            submitCampaignMocked.Setup(p => p.GetAttribute(Constants.ListingId, It.IsAny<IEnumerable<CustomAttribute>>())).Returns(externalId);
            
            if (string.IsNullOrEmpty(externalId))
            {
                submitCampaignMocked.Verify(p => p.SendListing(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()), Times.Once);
                submitCampaignMocked.Verify(p => p.ProcessResult(), Times.Once);
                submitCampaignMocked.Verify(p => p.ModifyListing(It.IsAny<string>()), Times.Never, "ModifyListing wasn't called no modification was needed");
            }
            else
            {
                submitCampaignMocked.Verify(p => p.ModifyListing(It.IsAny<string>()), Times.Once, "ModifyListing was called with the externalId returned by the add");
                submitCampaignMocked.Verify(p => p.SendListing(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()), Times.Never);
            }

            result.Should().Be(expectedResult);
        }

Pero me da este error:

Message: 
System.ArgumentException : Cannot set up AutoscoutSubmitCampaign.GetAttribute because it is not accessible to the proxy generator used by Moq:
Can not create proxy for method System.String GetAttribute(System.String, System.Collections.Generic.IEnumerable`1[PartnerCommunicator.Abstractions.Models.CustomAttribute]) because it or its declaring type is not accessible. Make it public, or internal and mark your assembly with [assembly: InternalsVisibleTo("DynamicProxyGenAssembly2")] attribute, because assembly Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout is not strong-named.

  Stack Trace: 
Guard.IsVisibleToProxyFactory(MethodInfo method) line 115
MethodExpectation.ctor(LambdaExpression expression, MethodInfo method, IReadOnlyList`1 arguments, Boolean exactGenericTypeArguments, Boolean skipMatcherInitialization, Boolean allowNonOverridable) line 88
ExpressionExtensions.<Split>g__Split|5_0(Expression e, Expression& r, MethodExpectation& p, Boolean assignment, Boolean allowNonOverridableLastProperty) line 219
ExpressionExtensions.Split(LambdaExpression expression, Boolean allowNonOverridableLastProperty) line 149
Mock.SetupRecursive[TSetup](Mock mock, LambdaExpression expression, Func`4 setupLast, Boolean allowNonOverridableLastProperty) line 645
Mock.Setup(Mock mock, LambdaExpression expression, Condition condition) line 500
Mock`1.Setup[TResult](Expression`1 expression) line 452
AutoscoutSubmitCampaignTests_L0.SendCampaign_WithExistingListing_ShouldCallModify(String externalId, Boolean expectedResult) line 136
--- End of stack trace from previous location ---

