Siguiendo la misma estructura de la anterior clase, necesito cubrir esta:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Mapper;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using Newtonsoft.Json;
using Omega.Business.Validation;
using PartnerCommunicator.Abstractions.Exceptions;
using PartnerCommunicator.Abstractions.Extensions;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Operations;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout
{
    public class AutoscoutSubmitPrices : SubmitPricesBase
    {
        private readonly AutoscoutSettings _settings;
        private Campaign _campaign;
        private readonly IAutoscoutMapper _mapper;
        internal ICampaignService _campaignService;

        private IEnumerable<string> ErrorValidationList { get; set; } = [];
        internal ILeasingService _leasingService;

        private AutoscoutListing RequestObject { get; set; }

        public AutoscoutSubmitPrices(string url, HttpClient httpClient, AutoscoutSettings settings, MappingDictionary dictionary)
            : base(url, dictionary: dictionary, httpClient: httpClient)
        {
            _settings = settings;
            _mapper = new AutoscoutMapper();
            _leasingService = new LeasingService();
            _campaignService = new CampaignService();
        }

        public override async Task<bool> SendPrices(Campaign campaign)
        {
            CheckParameters(campaign.I18NItems?.FirstOrDefault()?.Car?.CustomAttributes);

            _campaign = campaign;

            SetComponentSettings();
           
            return await ReadInformation().ConfigureAwait(false)
                && await SendRequestToMarketplaceAsync().ConfigureAwait(false)
                && await ProcessResult().ConfigureAwait(false);
        }

        public override async Task<bool> ReadInformation()
        {
            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);

            List<Error> errors;
            (var mappedEntity, errors) = _mapper.ToAutoscoutListing(_campaign, []);
			if (errors?.Count > 0)
			{
				Errors.AddRange(errors);
				if (errors.Any(p => p.ErrorType == Error.Type.Error))
					return false;
			}

			(var remoteListing, errors) = await _campaignService.GetListing(_httpClient, RequestUrl, listingId, RequestObject);

            if (errors?.Count > 0)
            {
                Errors.AddRange(errors);
				if (errors.Any(p => p.ErrorType == Error.Type.Error))
					return false;
			}            
            RequestObject = _campaignService.GetPutPayload(mappedEntity, remoteListing, false);
            return RequestObject != null;          
        }

        public override async Task<bool> SendRequestToMarketplaceAsync()
        {
            var carData = _campaign.I18NItems?.FirstOrDefault().Car;
            var listingId = GetAttribute(Constants.ListingId, carData?.CustomAttributes);

            return await ModifyListing(listingId);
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

        public override async Task<bool> ProcessResult()
        {
            return Errors?.Count > 0
                       ? await Task.FromResult(false)
                       : await Task.FromResult(true);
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

