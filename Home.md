using Ald.Omega.Dispatcher.Domain;

using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using Infrastructure;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator.Models;
using MarketplaceHelper.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Options;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.ServiceBus.Messages;

namespace MarketplaceCommunicator.ResultProcessors
{
    /// <summary>
    /// Feed campaign operations
    /// </summary>
    public class ProcessFeedCampaign : ProcessFeedCampaignBase, IProcessFeedBase
    {
		/// <summary>
		/// Service Settings
		/// </summary>
		private readonly IMailsService _mailsService;		
        private readonly ICampaignParentRepository _campaignParentRepository;
        List<CampaignGroupSubmission.CampaignSubmission> campaignsSQLToCreateOrder = null;
        private readonly IHttpClientFactory _httpClientFactory;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="campaignRepository"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="campaignGroupRepository"></param>
        /// <param name="campaignParentRepository"></param>
        /// <param name="campaignOfferRepository"></param>
        /// <param name="flatFileCosmosDBServices"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="mailsService"></param>
        /// <param name="configuration"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="batchRepository"></param>
        /// <param name="serviceBusGeneric"></param>
        /// <param name="batchServiceBusSender"></param>
        /// <param name="httpClientFactory"></param>
        public ProcessFeedCampaign(RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, 
            IPlasmaLogger plasmaLogger, 
            ICountryDelegationRepository countryDelegationRepository, 
            ICampaignCosmosDBServices campaignCosmosDBServices, 
            ICampaignGroupRepository campaignGroupRepository, 
            ICampaignParentRepository campaignParentRepository, 
            ICampaignOfferRepository campaignOfferRepository, 
            IFlatFileCosmosDBServices flatFileCosmosDBServices, 
            IOptions<ServiceSettings> serviceSettings, 
            IMailsService mailsService, 
            IConfiguration configuration, 
            IServiceBusMessageRepository serviceBusMessageRepository, 
            IBatchRepository batchRepository,      
            IHttpClientFactory httpClientFactory,
            Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric serviceBusGeneric,
            IBatchServiceBusSender batchServiceBusSender) : base(
                campaignRepository, 
                plasmaLogger, 
                campaignCosmosDBServices, 
                campaignGroupRepository, 
                campaignOfferRepository, 
                flatFileCosmosDBServices, 
                serviceBusMessageRepository, 
                batchRepository,
                serviceBusGeneric,
                batchServiceBusSender, serviceSettings)
        {			
			_mailsService = mailsService;
            _campaignParentRepository = campaignParentRepository;
            _httpClientFactory = httpClientFactory;
        }

        /// <summary>
        /// Build objects
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <returns></returns>
        public async Task Run(SubmissionResult submissionResult)
        {
            List<CampaignGroupSubmission> campaignsGroupsSubmission = null;
            List<ProcessBusBase> busCampaigns = null;
            List<CampaignGroupSubmission> campaignGroupsSQLProcessed = null;
            List<CampaignGroupSubmission.CampaignParentSubmission> campaignParentsSQLProcessed = null;
            ProcessSubmissionData processSubmissionData = null;
            campaignsSQLToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();
            CampaignMarketplaceStatus newStatus = CampaignMarketplaceStatus.Published;
            FeedStatus newFeedStatus = FeedStatus.ProcessedOK;
            CampaignMessage busCampaign = null;
            int campaignPublishedOK = 0;
            var errorDetail = string.Empty;

            int submissionId = submissionResult.SubmissionId;
            string feedSubmissionId = submissionResult.FeedSubmissionId;
            int countryDelegationId = submissionResult.CountryDelegationId;
            string country = submissionResult.Country;

            CampaignGroupSubmission.CampaignSubmission mainCampaignSQL = null;

            campaignsGroupsSubmission = GetCampaignGroupsReal(submissionId, countryDelegationId);

            busCampaigns = new List<ProcessBusBase>();
            campaignGroupsSQLProcessed = new List<CampaignGroupSubmission>();
            campaignParentsSQLProcessed = new List<CampaignGroupSubmission.CampaignParentSubmission>();         
            
            if (campaignsGroupsSubmission?.Count > 0)
            {                
                foreach (var groupSQL in campaignsGroupsSubmission)
                {
                    List<MarketplaceResultLine> campaignErrors = null;
                    List<MarketplaceResultLine> campaignWarnings = null;
                    List<MarketplaceResultLine> campaignParentErrors = null;
                    if (submissionResult.MarketplaceResult != null && submissionResult.MarketplaceResult is MarketplaceResultCampaign)
                    {
                        //To identify if there is an error main campaign
                        campaignErrors = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(groupSQL.SKU, EnumErrorType.Error);
                        campaignWarnings = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(groupSQL.SKU, EnumErrorType.Warning);
                        //////To identify if there is an error in the parent too
                        campaignParentErrors = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(groupSQL.CampaignParent.SKU, EnumErrorType.Error);
                    }

                    //The main campaign of the group. We arent storing its information
                    mainCampaignSQL = groupSQL.Campaigns.FirstOrDefault();                    

                    if (mainCampaignSQL != null)
                    {                        
                        FillObjectsProcessResultFeed(submissionResult, out newStatus, ref newFeedStatus, out busCampaign, out campaignPublishedOK, out errorDetail, campaignErrors, campaignWarnings, mainCampaignSQL, groupSQL);

                        var campaignParentCountryDelegation = groupSQL.CampaignParent.CampaignParentCountryDelegation?.SingleOrDefault(x => x.CountryDelegationId == countryDelegationId && x.PublicationStatus == CampaignMarketplaceStatus.PublishingPendingToProcess.ToString());

                        if (campaignParentCountryDelegation != null)
                        {
                            //If it was an error in the parent we prepare to save the new status
                            if (campaignParentErrors?.Count>0)
                            {                            
                            
                                campaignParentCountryDelegation.PublicationStatus = CampaignMarketplaceStatus.PublishingError.ToString();
                                campaignParentCountryDelegation.PublicationErrorDetail = string.Join("; ", campaignParentErrors);
                                campaignParentCountryDelegation.SubmissionError = string.Join("; ", campaignParentErrors);
                                _plasmaLogger.WriteLog(submissionResult.FeedSubmissionId, LogCodes.SubmitCreateCampaignFeeds, "", $"Warning - CampaignParent '{groupSQL.CampaignParent?.Id}' is not published in Amazon");
                            }
                            else
							{
                                var currentTime = DateTime.Now.ToUniversalTime();
                                campaignParentCountryDelegation.PublicationStatus = CampaignMarketplaceStatus.Published.ToString();
                                campaignParentCountryDelegation.PublicationDate = new DateTime(currentTime.Year, currentTime.Month, currentTime.Day, currentTime.Hour, currentTime.Minute, currentTime.Second);
                            }
                            campaignParentsSQLProcessed.Add(groupSQL.CampaignParent);
                        }
                        
                        campaignGroupsSQLProcessed.Add(groupSQL);                    

                        busCampaigns.Add(new ProcessBusBase()
                        {
                            BusEntity = busCampaign,
                            Locale = submissionResult.OwnerSubscriptionFilter
                        });
                        _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"current bus campaigns {busCampaigns.Count}");
                    }
                    else
                    {
                        _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"MainCampaignSQL not found");
                    }
                }
            }
            else
            {
                _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"There is no campaignsGroupsSQL to process SubmissionId:{submissionResult.SubmissionId} CD:{submissionResult.CountryDelegationId}");
            }
            if (submissionResult.HasErrors)
            {
                //Validate that all skus in the error list belong to a group within the submission
                try
                {
                    newFeedStatus = CheckErrorSkus(submissionResult, campaignsGroupsSubmission, newFeedStatus);
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(submissionResult.FeedSubmissionId, LogCodes.SubmitCreateCampaignFeeds, "", "Error getting the flatfile from cosmos", CustomJsonConvert.SerializeObject(ex));
                }
            }

			//If feed status is KO
			if (newFeedStatus == FeedStatus.ProcessedKO)
			{
                //Update in cosmos the response result
				await UpdateErrorResponseFlatFile(submissionResult);
			}

			processSubmissionData = new ProcessSubmissionData()
            {
                Country = country ?? countryDelegationId.ToString(),
                SubmissionId = submissionId,
                Status = newFeedStatus,
                Campaigns = null,
                CampaignGroups = campaignGroupsSQLProcessed,
				FeedType = submissionResult.FeedType,
				MarketplaceSubmissionId = feedSubmissionId,
                ValidItems = campaignPublishedOK,
                CampaignParents = campaignParentsSQLProcessed
            };
            await StoreSubmitCampaignResult(processSubmissionData, busCampaigns, ActionEvolution.Feed, "ProcessFeedCampaign", countryDelegationId);

            if (submissionResult.MarketplaceType == "Mock" && submissionResult.FeedType!=EnumFeedType.UpdateImages.ToString())
            {				
                // Create new order in MockAmazon if mock
                await CreateOrdersIfMock(campaignsSQLToCreateOrder);
            }

        }

        
        /// <summary>
        /// Fill objects depends on the action "Update" "Creation" and it the submission was ok or wrong
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <param name="newStatus"></param>
        /// <param name="newFeedStatus"></param>
        /// <param name="busCampaign"></param>
        /// <param name="campaignPublishedOK"></param>
        /// <param name="errorDetail"></param>
        /// <param name="campaignErrors"></param>
        /// <param name="campaignWarnings"></param>
        /// <param name="campaignSubmission"></param>
        /// <param name="campaignGroupSubmission"></param>
        private void FillObjectsProcessResultFeed(SubmissionResult submissionResult, out CampaignMarketplaceStatus newStatus, ref FeedStatus newFeedStatus, out CampaignMessage busCampaign, out int campaignPublishedOK, out string errorDetail, List<MarketplaceResultLine> campaignErrors, List<MarketplaceResultLine> campaignWarnings, CampaignGroupSubmission.CampaignSubmission campaignSubmission, CampaignGroupSubmission campaignGroupSubmission)
        {
			string marketplaceId;
            campaignPublishedOK = 0;
			StringBuilder errorBuilder = new StringBuilder();
			CampaignActions buscampaignsAction = CampaignActions.PublishCampaignMarketplace;
            var campaignGroupCountryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation.Single(x => x.CountryDelegationId == submissionResult.CountryDelegationId);

            if (campaignErrors == null || campaignErrors.Count == 0)
            {
                campaignPublishedOK++;
                if (submissionResult.FeedType != EnumFeedType.FeedUpdateCampaign.ToString() ||
                    campaignGroupCountryDelegation.PublicationStatus != CampaignMarketplaceStatus.Published.ToString())
                {
                    campaignsSQLToCreateOrder.Add(campaignSubmission);
                }
                newFeedStatus = FeedStatus.ProcessedOK;
                newStatus = CampaignMarketplaceStatus.Published;
                //If it's an update, we dont set the published Date and the action UpdateCampaignMarketplace
                if (submissionResult.Update)
                {
                    buscampaignsAction = CampaignActions.UpdateCampaignMarketplace;
                }
                //If it's an creation, we must set the published Date and the action PublishCampaignMarketplace
                else
                {
                    buscampaignsAction = CampaignActions.PublishCampaignMarketplace;

                    // Set publication date when published
                    var currentTime = DateTime.Now.ToUniversalTime();
                    campaignGroupCountryDelegation.PublicationDate = new DateTime(currentTime.Year, currentTime.Month, currentTime.Day, currentTime.Hour, currentTime.Minute, currentTime.Second);
                }
            }
            else
            {
                newFeedStatus = FeedStatus.ProcessedKO;
				errorBuilder.Append($"Errors:\"");
				

				foreach (var error in campaignErrors)
                {
					errorBuilder.Append($"{error.ErrorMessage};");
                }
				errorBuilder.Append("\"");
                newStatus = CampaignMarketplaceStatus.PublishingError;
                //If it's an update, always the status should be Published and we are sending the error through the SB. The action is UpdateCampaignMarketplace
                if (submissionResult.Update)
                    //&& groupSQL?.SubmissionCampaignGroup?.Submission?.Requests?.FirstOrDefault()?.RequestTypeId != (int)RequestTypeEnum.CampaignReactivation)
                {
                    buscampaignsAction = CampaignActions.UpdateCampaignMarketplace;
                    //Updating it should be Published not Error!!!
                    newStatus = CampaignMarketplaceStatus.Published;
                }
                //If it's a creation, the status should be PublishingError and we are sending the error through the SB. The action is PublishCampaignMarketplace
                else
                {
                    buscampaignsAction = CampaignActions.PublishCampaignMarketplace;
                }
            }

            if(campaignWarnings != null && campaignWarnings.Count > 0)
            {
				errorBuilder.Append($",Warnings:\"");
                foreach (var warning in campaignWarnings)
                {
					errorBuilder.Append($"\t{warning.ErrorMessage};");
                }
				errorBuilder.Append("\"");
            }
			errorDetail = errorBuilder.ToString();
            campaignGroupCountryDelegation.PublicationStatus = newStatus.ToString();
            campaignGroupCountryDelegation.PublicationErrorDetail = errorDetail;
            campaignGroupCountryDelegation.SubmissionError = errorDetail;

            marketplaceId = campaignGroupSubmission.MarketplaceIdEnc;

            busCampaign = new CampaignMessage(buscampaignsAction, campaignSubmission.CampaignCountryId, campaignSubmission.LaunchDate, newStatus.ToString(), campaignSubmission.OmegaId, campaignSubmission.GroupSKU, campaignGroupSubmission.CampaignParent.SKU, marketplaceId)
            {
                ErrorDetail = errorDetail
            };
        }
        private async Task CreateOrdersIfMock(List<CampaignGroupSubmission.CampaignSubmission> campaignsSQLToCreateOrder)
        {

            try
            {
                if (campaignsSQLToCreateOrder?.Count > 0)
                {
                    MockMarketplaceComunicator mockMarketplaceComunicator = new MockMarketplaceComunicator(_httpClientFactory, _plasmaLogger, _serviceSettings);
                    await mockMarketplaceComunicator.CreateAutoOrderWithPublishedCampaigns(campaignsSQLToCreateOrder);
                }
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog("-", LogCodes.Warning, "", $"Error CreateOrdersIfMock", exceptionMessage:CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }
        /// <summary>
        /// Check if there are errors in other skus. Different of the included in the submission
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <param name="campaignGroupsSQL"></param>
        /// <param name="feedStatus"></param>
        /// <returns></returns>
        private FeedStatus CheckErrorSkus(SubmissionResult submissionResult, List<CampaignGroupSubmission> campaignGroupsSQL, FeedStatus feedStatus)
        {
            if (submissionResult.MarketplaceResult != null)
            {
                List<string> idsToLookFor = new List<string>();
                var campaignsGroups = campaignGroupsSQL.Select(p => p.SKU).ToList();
                var campaignsParents = campaignGroupsSQL.Select(p => p.CampaignParent.SKU).ToList();

                idsToLookFor.AddRange(campaignsGroups);
                idsToLookFor.AddRange(campaignsParents);
                var notControlledLines = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetNotEntitiesErrors(idsToLookFor);
                if (notControlledLines?.Count > 0)
                {
                    var errorDetail = string.Empty;
                    notControlledLines.ForEach(p => errorDetail += ((p as MarketplaceResultLineCampaign).SKU + ";"));
                    _plasmaLogger.WriteLog("-", LogCodes.Warning, "", $"There are errors in the result flatfile with sku that doesn't exists in the submission {errorDetail}");
                    return FeedStatus.ProcessedKO;
                }
            }
            return feedStatus;
        }
  
    }
}
