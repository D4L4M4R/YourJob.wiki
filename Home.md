Ahora hay que hacer exactamente lo mismo con esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using Infrastructure;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator.Models;
using MarketplaceHelper.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Options;
using Omega.Business.Base.Enums;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using static Infrastructure.InfrastructureConstants;

namespace MarketplaceCommunicator.ResultProcessors
{
    /// <summary>
    /// Feed campaign offer operation
    /// </summary>

    public class ProcessFeedCampaignOffer : ProcessFeedCampaignBase, IProcessFeedBase
    {   
        /// <summary>
        /// Mail service
        /// </summary>
        private readonly IMailsService _mailsService;
        
        List<CampaignSQL> campaignsSQLToCreateOrder = null;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="campaignRepository"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="campaignGroupRepository"></param>
        /// <param name="campaignOfferRepository"></param>
        /// <param name="flatFileCosmosDBServices"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="mailsService"></param>
        /// <param name="configuration"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="batchRepository"></param>
        /// <param name="serviceBusGeneric"></param>
        /// <param name="batchServiceBusSender"></param>
        public ProcessFeedCampaignOffer(RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, IPlasmaLogger plasmaLogger, ICountryDelegationRepository countryDelegationRepository, 
            ICampaignCosmosDBServices campaignCosmosDBServices, ICampaignGroupRepository campaignGroupRepository, ICampaignOfferRepository campaignOfferRepository,
            IFlatFileCosmosDBServices flatFileCosmosDBServices, IOptions<ServiceSettings> serviceSettings, IMailsService mailsService, IConfiguration configuration, 
            IServiceBusMessageRepository serviceBusMessageRepository,  IBatchRepository batchRepository, 
            Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric serviceBusGeneric, IBatchServiceBusSender batchServiceBusSender) : base(
                campaignRepository, plasmaLogger, campaignCosmosDBServices, campaignGroupRepository, campaignOfferRepository, flatFileCosmosDBServices, serviceBusMessageRepository, 
                batchRepository, serviceBusGeneric, batchServiceBusSender, serviceSettings)
        {
            _mailsService = mailsService;
        }

        /// <summary>
        /// Build objects
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <returns></returns>
        public async Task Run(SubmissionResult submissionResult)
        {
            List<CampaignOfferSQL> campaignOffers = null;
            List<string> campaignsProcessed = null;
            List<ProcessBusBase> busCampaigns = null;
            List<CampaignOfferSQL> campaignOffersSQLProcessed = null;
            ProcessSubmissionData processSubmissionData = null;
            campaignsSQLToCreateOrder = new List<CampaignSQL>();
            CampaignOfferStatusEnum newStatus = CampaignOfferStatusEnum.Published;
            FeedStatus newFeedStatus = FeedStatus.ProcessedOK;
            string campaignId = string.Empty;
            CampaignMessage busCampaign = null;
            int campaignOfferPublishedOK = 0;
            var errorDetail = string.Empty;

            int submissionId = submissionResult.SubmissionId;
            string feedSubmissionId = submissionResult.FeedSubmissionId;
            int countryDelegationId = submissionResult.CountryDelegationId;
            string country = submissionResult.Country;
            string parentSku = string.Empty;

            campaignOffers = await GetCampaignOffersReal(submissionId, countryDelegationId);

            busCampaigns = new List<ProcessBusBase>();
            campaignOffersSQLProcessed = new List<CampaignOfferSQL>();            
            campaignsProcessed = new List<string>();

            if (campaignOffers?.Count > 0)
            {
                #region Only for testing purposes
                //----------------------------------------------
                //submissionResult.CampaignSubmitError = new List<CampaignSubmissionResultError>()
                //{
                //    new CampaignSubmissionResultError()
                //    {
                //        Errors = new List<SubmissionErrorInfo>()
                //        {
                //            new SubmissionErrorInfo()
                //            {
                //                ErrorCode = "234324",
                //                ErrorMessage = "Error de prueba",
                //                ErrorType = "Tipo de prueba"
                //            }
                //        },
                //        OriginalRecordNumber = 1,
                //        Sku = "32432423"                    
                //    }
                //};
                //submissionResult.RecordsSuccessful = 0;
                //-----------------------------------------------
                #endregion
                foreach (var campaignOffer in campaignOffers)
                {
                    List<MarketplaceResultLine> campaignOfferErrors = null;
                    List<MarketplaceResultLine> campaignOfferWarnings = null;

                    if (submissionResult.MarketplaceResult != null && submissionResult.MarketplaceResult is MarketplaceResultCampaign)
                    {
                        campaignOfferErrors = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(campaignOffer.Campaign.CampaignGroup.SKU, EnumErrorType.Error);
                        campaignOfferWarnings = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(campaignOffer.Campaign.CampaignGroup.SKU, EnumErrorType.Warning);
                    }

                    FillObjectsProcessResultFeed(submissionResult, out newStatus, ref newFeedStatus, out busCampaign, out campaignOfferPublishedOK, out errorDetail, campaignOfferErrors, campaignOfferWarnings, campaignOffer);

                    
                    campaignOffer.Status = newStatus.ToString();
                    campaignOffersSQLProcessed.Add(campaignOffer);                    

                    busCampaigns.Add(new ProcessBusBase()
                    {
                        BusEntity = busCampaign,
                        Locale = submissionResult.OwnerSubscriptionFilter
                    });
                    _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"current bus campaigns {busCampaigns.Count}");
                }
            }
            else
            {
                _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"There is no campaignsGroupsSQL to process SubmissionId:{submissionResult.SubmissionId} CD:{submissionResult.CountryDelegationId}");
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
                CampaignOffers = campaignOffersSQLProcessed,
                MarketplaceSubmissionId = feedSubmissionId,
                ValidItems = campaignOfferPublishedOK
            };
            await StoreSubmitCampaignResult(processSubmissionData, busCampaigns, ActionEvolution.CampaignOfferFeedProcessed, "ProcessFeedCampaignOffer", countryDelegationId);
        }

        /// <summary>
        /// Obtain info from database
        /// </summary>
        /// <param name="submissionId"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        private async Task<List<CampaignOfferSQL>> GetCampaignOffersReal(int submissionId, int countryDelegationId)
        {
            List<CampaignOfferSQL> campaignsOffers = null;

            campaignsOffers = await _campaignOfferRepository.GetBySubmissionId(submissionId, countryDelegationId);

            return campaignsOffers;
        }
        /// <summary>
        /// Fill objects depends on the action "Update" "Creation" and it the submission was ok or wrong
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <param name="newStatus"></param>
        /// <param name="newFeedStatus"></param>
        /// <param name="busCampaign"></param>
        /// <param name="campaignOfferPublishedOK"></param>
        /// <param name="errorDetail"></param>
        /// <param name="campaignErrors"></param>
        /// <param name="campaignWarnings"></param>
        /// <param name="campaignOffer"></param>
        private void FillObjectsProcessResultFeed(SubmissionResult submissionResult, out CampaignOfferStatusEnum newStatus, ref FeedStatus newFeedStatus, out CampaignMessage busCampaign, out int campaignOfferPublishedOK, out string errorDetail, List<MarketplaceResultLine> campaignErrors, List<MarketplaceResultLine> campaignWarnings, CampaignOfferSQL campaignOffer)
        {
            campaignOfferPublishedOK = 0;
            errorDetail = string.Empty;
            CampaignActions buscampaignsAction = CampaignActions.PublishCampaignOfferMarketplace;
            CampaignOfferStatusEnum offerPreviousStatus = (CampaignOfferStatusEnum)Enum.Parse(typeof(CampaignOfferStatusEnum), campaignOffer.Status);

            if (campaignErrors == null || campaignErrors.Count == 0)
            {
                campaignOfferPublishedOK++;
                newFeedStatus = FeedStatus.ProcessedOK;

                //Set new status according to previous status
                switch (offerPreviousStatus)
                {
                    case CampaignOfferStatusEnum.PublishingPendingToProcess:
                        newStatus = CampaignOfferStatusEnum.Published;
                        break;
                    case CampaignOfferStatusEnum.CancelPendingToProcess:
                        newStatus = CampaignOfferStatusEnum.Cancelled;
                        break;
                    default:
                        newStatus = offerPreviousStatus;
                        break;
                }

                // get campaign publication date when published
                var currentTime = DateTime.Now.ToUniversalTime();
            }
            else
            {
                newFeedStatus = FeedStatus.ProcessedKO;
                errorDetail = $"Errors:\"";
                foreach (var error in campaignErrors)
                {
                    errorDetail += $"{error.ErrorMessage};";
                }
                errorDetail += "\"";

                //Set new status according to previous status
                switch (offerPreviousStatus)
                {
                    case CampaignOfferStatusEnum.PublishingPendingToProcess:
                        newStatus = CampaignOfferStatusEnum.PublishingError;
                        break;
                    case CampaignOfferStatusEnum.CancelPendingToProcess:
                        newStatus = CampaignOfferStatusEnum.CancelError;
                        break;
                    default:
                        newStatus = offerPreviousStatus;
                        break;
                }
            }

            if (campaignWarnings != null && campaignWarnings.Count > 0)
            {
                errorDetail += $",Warnings:\"";
                foreach (var warning in campaignWarnings)
                {
                    errorDetail += $"\t{warning.ErrorMessage};";
                }
                errorDetail += "\"";
            }

            campaignOffer.Status = newStatus.ToString();
            campaignOffer.Campaign.SetErrorDetail(errorDetail);
            var campaignSQL = campaignOffer.Campaign;
            busCampaign = new CampaignMessage(buscampaignsAction, campaignSQL.CampaignCountryId, campaignSQL.LaunchDate, newStatus.ToString(), campaignSQL.OmegaId, campaignSQL.CampaignGroup.SKU, campaignSQL.CampaignGroup.Car.CampaignParent.SKU)
            {
                ErrorDetail = errorDetail
            };
        }

   
    }
}


Ya tengo esto preparado:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using Infrastructure;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator.ResultProcessors;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Base.Enums;
using RepositorySQLServer.Repositories;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace MarketplaceCommunicator.Test.ResultProccesors
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ProcessFeedCampaignOfferTest_L0
    {
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
        private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Mock<ICampaignGroupRepository> _campaignGroupRepository;
        private readonly Mock<ICampaignOfferRepository> _campaignOfferRepository;
        private readonly Mock<IFlatFileCosmosDBServices> _flatFileCosmosDBServices;
        private readonly Mock<IOptions<ServiceSettings>> _serviceSettings;
        private readonly Mock<IMailsService> _mailsService;
        private readonly Mock<IConfiguration> _configuration;
        private readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;
        private readonly Mock<IBatchRepository> _batchRepository;
        private readonly Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> _serviceBusGeneric;
        private readonly Mock<IBatchServiceBusSender> _batchServiceBusSender;

        private readonly Mock<ProcessFeedCampaignOffer> _processFeedCampaignOffer;

        public ProcessFeedCampaignOfferTest_L0()
        {
            _campaignRepository = new Mock<ICampaignRepository>(MockBehavior.Strict);
            _plasmaLogger = new Mock<IPlasmaLogger>(MockBehavior.Strict);
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>(MockBehavior.Strict);
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
            _campaignGroupRepository = new Mock<ICampaignGroupRepository>(MockBehavior.Strict);
            _campaignOfferRepository = new Mock<ICampaignOfferRepository>(MockBehavior.Strict);
            _flatFileCosmosDBServices = new Mock<IFlatFileCosmosDBServices>(MockBehavior.Strict);
            _serviceSettings = new Mock<IOptions<ServiceSettings>>(MockBehavior.Strict);
            _mailsService = new Mock<IMailsService>(MockBehavior.Strict);
            _configuration = new Mock<IConfiguration>(MockBehavior.Strict);
            _serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>(MockBehavior.Strict);
            _batchRepository = new Mock<IBatchRepository>(MockBehavior.Strict);
            _serviceBusGeneric = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>(MockBehavior.Strict);
            _batchServiceBusSender = new Mock<IBatchServiceBusSender>(MockBehavior.Strict);

            _processFeedCampaignOffer = new Mock<ProcessFeedCampaignOffer>(
                _campaignRepository,
                _plasmaLogger,
                _countryDelegationRepository,
                _campaignCosmosDBServices,
                _campaignGroupRepository,
                _campaignOfferRepository,
                _flatFileCosmosDBServices,
                _serviceSettings,
                _mailsService,
                _configuration,
                _serviceBusMessageRepository,
                _batchRepository,
                _serviceBusGeneric,
                _batchServiceBusSender
            );

            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
        }
    }
}
