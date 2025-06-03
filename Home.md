Necesito terminar de cubrir esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;

using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using Infrastructure;
using MarketplaceCommunicator.Models;
using MarketplaceHelper.Models;
using Microsoft.Extensions.Options;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using Ald.Omega.Dispatcher.ServiceBus.Interfaces;

[assembly: InternalsVisibleTo("XUnitTestMarketPlaceCommunicator")]
namespace MarketplaceCommunicator.ResultProcessors
{
    /// <summary>
    /// Process feed other campaign operations
    /// </summary>
    public class ProcessFeedOtherCampaignOperations : ProcessFeedCampaignBase, IProcessFeedBase
    {
        private readonly ICountryDelegationRepository _countryDelegationRepository;
        private readonly IHttpClientFactory _httpClientFactory;
        private readonly IRequestRepository _requestRepository;

        /// <summary>
        /// Default constructor
        /// </summary>
        /// <param name="campaignRepository"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="requestRepository"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="campaignGroupRepository"></param>
        /// <param name="campaignOfferRepository"></param>
        /// <param name="flatFileCosmosDBServices"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="batchRepository"></param>
        /// <param name="httpClientFactory"></param>
        /// <param name="serviceBusGeneric"></param>
        /// <param name="batchServiceBusSender"></param>
        public ProcessFeedOtherCampaignOperations(RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, IPlasmaLogger plasmaLogger, ICountryDelegationRepository countryDelegationRepository,
            IRequestRepository requestRepository, ICampaignCosmosDBServices campaignCosmosDBServices, ICampaignGroupRepository campaignGroupRepository,
            ICampaignOfferRepository campaignOfferRepository, IFlatFileCosmosDBServices flatFileCosmosDBServices, IOptions<ServiceSettings> serviceSettings,
            IServiceBusMessageRepository serviceBusMessageRepository, IBatchRepository batchRepository,
            IHttpClientFactory httpClientFactory, Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric serviceBusGeneric, IBatchServiceBusSender batchServiceBusSender) : base(campaignRepository,
                plasmaLogger, campaignCosmosDBServices, campaignGroupRepository,
                campaignOfferRepository, flatFileCosmosDBServices, serviceBusMessageRepository,
                batchRepository, serviceBusGeneric, batchServiceBusSender, serviceSettings)
        {
            _countryDelegationRepository = countryDelegationRepository;
            _requestRepository = requestRepository;
            _httpClientFactory = httpClientFactory;
        }
        /// <summary>
        /// Process result
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <returns></returns>
        public async Task Run(SubmissionResult submissionResult)
        {
            List<CampaignGroupSubmission> campaignGroupsSQL = null;
            List<ProcessBusBase> busCampaigns = new List<ProcessBusBase>();
            List<CampaignGroupSubmission> campaignGroupsSQLProcessed = new List<CampaignGroupSubmission>();
            ProcessSubmissionData processSubmissionData = null;
            FeedStatus newFeedStatus = FeedStatus.ProcessedOK;
            string errorDetail = string.Empty;
            List<string> sKUsWithErrors = new List<string>();
            List<RequestSQL> requests = null;
            var campaignsToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();

            int submissionId = submissionResult.SubmissionId;
            string feedSubmissionId = submissionResult.FeedSubmissionId;
            int countryDelegationId = submissionResult.CountryDelegationId;
            string country = submissionResult.Country;
            string feedType = submissionResult.FeedType;
            var errorDetailAux = string.Empty;

            campaignGroupsSQL = GetCampaignGroupsReal(submissionId, countryDelegationId);
            if (campaignGroupsSQL == null)
            {
                WriteLogHelper($"CampaignGroups not found for submissionId {submissionId} and countryDelegationId {countryDelegationId}", "", LogCodes.Error);
                throw new InvalidOperationException($"CampaignGroups not found for submissionId {submissionId} and countryDelegationId {countryDelegationId}");
            }

            try
            {
                requests = await _requestRepository.GetBySubmissionIdAsync(submissionId);
            }
            catch (Exception ex)
            {
                WriteLogHelper($"{ex.Message}", CustomJsonConvert.SerializeObject(ex), LogCodes.Error);
            }

            if (!requests?.Any() ?? false)
            {
                WriteLogHelper($"Requests not found for submissionId {submissionId} and countryDelegationId {countryDelegationId}", "", LogCodes.Error);
                throw new InvalidOperationException($"Requests not found for submissionId {submissionId} and countryDelegationId {countryDelegationId}");
            }

            foreach (var campaignGroupSQL in campaignGroupsSQL)
            {

                if (campaignGroupSQL.Campaigns == null)
                {
                    _plasmaLogger.WriteLog(campaignGroupSQL.Id.ToString(), LogCodes.Error, "", $"Campaign group {campaignGroupSQL.Id} without campaigns");
                    throw new InvalidOperationException($"Campaign group {campaignGroupSQL.Id} without campaigns");
                }

                if (submissionResult.MarketplaceResult != null && submissionResult.MarketplaceResult is MarketplaceResultCampaign)
                {
                    var orderCampaignErrors = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(campaignGroupSQL.SKU);

                    if (orderCampaignErrors?.Count > 0)
                    {
                        errorDetailAux = string.Empty;
                        orderCampaignErrors.ForEach(p => errorDetailAux += p.ErrorMessage + ";");

                        newFeedStatus = FeedStatus.ProcessedKO;
                        errorDetail = $"Error Processing Campaign: {errorDetailAux}";
                        sKUsWithErrors.Add(campaignGroupSQL.SKU);
                         

                    }
                    else
                    {
                        errorDetail = string.Empty;
                    }
                }
                else
                {
                    errorDetail = string.Empty;
                }

                ProcessCampaignOtherOperation(submissionResult, busCampaigns, campaignGroupsSQLProcessed, requests.First().RequestType, errorDetail, campaignGroupSQL, countryDelegationId, campaignsToCreateOrder);
            }

            if (campaignsToCreateOrder?.Any() ?? false)
            {
                await CreateOrdersIfMock(campaignsToCreateOrder);
            }

            if (submissionResult.MarketplaceResult != null && submissionResult.MarketplaceResult is MarketplaceResultCampaign)
            {
                //Look for errors with SKUs that are not found in the submission
                var errorsNotInSubmission = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetNotEntitiesErrors(sKUsWithErrors);
                if (errorsNotInSubmission?.Count > 0)
                {
                    newFeedStatus = FeedStatus.ProcessedKO;
                    errorDetail = $"Errors processing submission {submissionId} with SKUs that don't exist in the submission:";
                    foreach (var error in errorsNotInSubmission)
                    {
                        if (!string.IsNullOrWhiteSpace(error.ErrorMessage))
                            errorDetail += $"\n{error}";
                    }
                    _plasmaLogger.WriteLog("", LogCodes.Error, "", errorDetail);
                }

            }
            //If feed status is KO
            if (newFeedStatus == FeedStatus.ProcessedKO)
            {
                await UpdateErrorResponseFlatFile(submissionResult);
            }

            processSubmissionData = new ProcessSubmissionData()
            {
                Country = country ?? countryDelegationId.ToString(),
                SubmissionId = submissionId,
                Status = newFeedStatus,
                CampaignGroups = campaignGroupsSQLProcessed,
                MarketplaceSubmissionId = feedSubmissionId,
                FeedType = submissionResult.FeedType
            };
            await StoreSubmitCampaignResult(processSubmissionData, busCampaigns, ActionEvolution.FeedStock, "ProcessFeedUpdateStock", countryDelegationId);
        }


        /// <summary>
        /// CreateOrdersIfMock
        /// </summary>
        /// <param name="campaignsSQLToCreateOrder"></param>
        /// <returns></returns>
        internal protected virtual async Task CreateOrdersIfMock(List<CampaignGroupSubmission.CampaignSubmission> campaignsSQLToCreateOrder)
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
                WriteLogHelper(ex.Message, CustomJsonConvert.SerializeObject(ex), LogCodes.Error);
            }
        }

        /// <summary>
        /// Change the campaign group country delegation publicationStatus depending on requestType and create the SB messages.
        /// If requestType is 'CancelCampaign' and there are no active campaigns within the campaignGroup, set the 'PublicationStatus' to 'Deprecated' and the 'DeprecateDate' to DateTime.Now
        /// If createAutoOrder is true and requestType is 'CampaignReactivation' or 'SubmitCampaign' add the campaign to 'campaignsToCreateOrder' collection
        /// </summary>
        /// <param name="submissionResult"></param>
        /// <param name="busCampaigns">The service bus message we should send</param>
        /// <param name="campaignGroupsSQLProcessed">All the campaign groups processed</param>
        /// <param name="requestType"></param>
        /// <param name="errorDetail"></param>
        /// <param name="campaignGroupSubmission"></param>
        /// <param name="countryDelegationId"></param>
        /// <param name="campaignsToCreateOrder">The campaigns that should create an self order -> mock and new campaign</param>
        /// <param name="createAutoOrder"></param>
        internal protected virtual void ProcessCampaignOtherOperation(SubmissionResult submissionResult, List<ProcessBusBase> busCampaigns, List<CampaignGroupSubmission> campaignGroupsSQLProcessed, RequestTypeEnum requestType, string errorDetail, CampaignGroupSubmission campaignGroupSubmission, int countryDelegationId, List<CampaignGroupSubmission.CampaignSubmission> campaignsToCreateOrder, bool createAutoOrder = false)
        {
            CampaignMessage busCampaign = null;
            var campaignGroupCountryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation.SingleOrDefault(x => x.CountryDelegationId == countryDelegationId);
            CampaignActions action;
            if (campaignGroupCountryDelegation == null)
            {
                throw new ArgumentException($"There is no campaign group country delegation {countryDelegationId} in the group {campaignGroupSubmission.Id}", nameof(campaignGroupSubmission));
            }
            var currentStatus = CampaignMarketplaceStatus.New(campaignGroupCountryDelegation.PublicationStatus);           
            

            switch (requestType)
            {
                case RequestTypeEnum rt when rt == RequestTypeEnum.CancelCampaign:
                    action = CampaignActions.CancelCampaign;
                    //Here it has sense to set the publication error detail
                    campaignGroupCountryDelegation.PublicationErrorDetail = errorDetail;
                    ManageCancelCampaign(errorDetail, campaignGroupCountryDelegation, currentStatus);
                    break;
                case RequestTypeEnum rt when rt == RequestTypeEnum.CampaignReactivation:
                case RequestTypeEnum rt2 when rt2 == RequestTypeEnum.SubmitCampaign:
                    action = ManageSubmitCampaignInAGroup(errorDetail, campaignGroupSubmission, campaignsToCreateOrder, ref createAutoOrder, campaignGroupCountryDelegation, currentStatus);
                    //Here it has sense to set the publication error detail
                    campaignGroupCountryDelegation.PublicationErrorDetail = errorDetail;
                    break;
                case RequestTypeEnum rt when rt == RequestTypeEnum.ChangePrice:
                    action = CampaignActions.UpdateCampaignMarketplace;
                    //Updating the campaign not change the campaignGroupCountry delegation status
                    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
                    break;                    
                case RequestTypeEnum rt when rt == RequestTypeEnum.CampaignCloseOperation:
                    action = CampaignActions.CloseOperation;
                    //Updating the campaign not change the campaignGroupCountry delegation status
                    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();                                        
                    break;
                case RequestTypeEnum rt when rt == RequestTypeEnum.ChangeStockCancelOrder:
                case RequestTypeEnum rt2 when rt2 == RequestTypeEnum.ChangeStockDecrease:
                case RequestTypeEnum rt3 when rt3 == RequestTypeEnum.ChangeStockIncrease:
                case RequestTypeEnum rt4 when rt4 == RequestTypeEnum.ChangeStockNewOrder:                
                default:
                    action = CampaignActions.UpdateStock;
                    if (currentStatus == CampaignMarketplaceStatus.UpdatingStock || 
                        currentStatus == CampaignMarketplaceStatus.UpdatingStockNewCampaign)
                    {
                        campaignGroupCountryDelegation.PublicationStatus = CampaignMarketplaceStatus.Published.ToString();
                    }
                    else
                    {
                        //Updating the campaign not change the campaignGroupCountry delegation status
                        campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
                    }
                    break;
            }            
            campaignGroupCountryDelegation.SubmissionError = errorDetail;
            campaignGroupsSQLProcessed.Add(campaignGroupSubmission);

            var campaignSubmission = campaignGroupSubmission.Campaigns?.OrderByDescending(x => x.Id).FirstOrDefault();
            if (campaignSubmission != null)
            {
                busCampaign = new CampaignMessage(action, campaignSubmission.CampaignCountryId, campaignSubmission.LaunchDate, campaignGroupCountryDelegation.PublicationStatus, campaignSubmission.OmegaId, campaignSubmission.GroupSKU, campaignGroupSubmission.CampaignParent.SKU, campaignGroupSubmission.MarketplaceIdEnc)
                {
                    ErrorDetail = errorDetail
                };
                busCampaigns.Add(new ProcessBusBase()
                {
                    BusEntity = busCampaign,
                    Locale = submissionResult.OwnerSubscriptionFilter
                });
            }
            else
            {
                WriteLogHelper($"Campaign with the group SKU '{campaignGroupSubmission.SKU}' identification not found to send the SB message", "", LogCodes.Error);
            }
        }
        /// <summary>
        /// When a campaign is cancelled a stock operation is send too
        /// </summary>
        /// <param name="errorDetail"></param>
        /// <param name="campaignGroupCountryDelegation"></param>
        /// <param name="currentStatus"></param>
        private void ManageCancelCampaign(string errorDetail, CampaignGroupFeeds.CountryDelegationFeed campaignGroupCountryDelegation, CampaignMarketplaceStatus currentStatus)
        {
            switch (currentStatus)
            {
                case CampaignMarketplaceStatus cs when cs == CampaignMarketplaceStatus.CancellationRequested:
                    var newCancelStatus = string.IsNullOrWhiteSpace(errorDetail) ? CampaignMarketplaceStatus.Cancelled.ToString() : CampaignMarketplaceStatus.CancelError.ToString();

                    campaignGroupCountryDelegation.PublicationStatus = newCancelStatus;
                    if (newCancelStatus == CampaignMarketplaceStatus.Cancelled.ToString())
                        campaignGroupCountryDelegation.CancelPublicationDate = DateTime.Now.ToUniversalTime();
                    break;
                //If the status is not CancellationRequested, we don't have to change anything
                default:
                    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
                    campaignGroupCountryDelegation.CancelPublicationDate = null;
                    break;
            }
        }        

        /// <summary>
        /// When a new campaign is sent in the same group, we reactivate the group or we are updating the stock of the current published group
        /// </summary>
        /// <param name="errorDetail"></param>
        /// <param name="campaignGroupSubmission"></param>
        /// <param name="campaignsToCreateOrder"></param>
        /// <param name="createAutoOrder"></param>
        /// <param name="campaignGroupCountryDelegation"></param>
        /// <param name="currentStatus"></param>
        /// <returns></returns>

        private CampaignActions ManageSubmitCampaignInAGroup(string errorDetail, CampaignGroupSubmission campaignGroupSubmission, List<CampaignGroupSubmission.CampaignSubmission> campaignsToCreateOrder, ref bool createAutoOrder, CampaignGroupFeeds.CountryDelegationFeed campaignGroupCountryDelegation, CampaignMarketplaceStatus currentStatus)
        {
            CampaignActions action = CampaignActions.PublishCampaignMarketplace;
            switch (currentStatus)
            {
                case CampaignMarketplaceStatus cs when
                        cs == CampaignMarketplaceStatus.PublishingPendingToProcess:
                    var newPublicationStatus = string.IsNullOrWhiteSpace(errorDetail) ? CampaignMarketplaceStatus.Published.ToString() : CampaignMarketplaceStatus.PublishingError.ToString();

                    createAutoOrder &= newPublicationStatus == CampaignMarketplaceStatus.Published.ToString();

                    campaignGroupCountryDelegation.PublicationStatus = newPublicationStatus;
                    campaignGroupCountryDelegation.CancelPublicationDate = null;
                    if (newPublicationStatus == CampaignMarketplaceStatus.Published.ToString())
                        campaignGroupCountryDelegation.PublicationDate = DateTime.Now.ToUniversalTime();
                    break;
                //If the status is not PublishingPendingToProcess, we don't have to change anything
                default:
                    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
                    break;
            }
            if (createAutoOrder)
            {
                var campaignToCreateOrder = campaignGroupSubmission.Campaigns?.FirstOrDefault(x => x.ValidationStatus == CampaignStatus.Created.ToString());
                if (campaignToCreateOrder != null)
                {
                    campaignsToCreateOrder.Add(campaignToCreateOrder);
                }
                else
                {
                    WriteLogHelper($"Error creating auto order for campaign group {campaignGroupSubmission.Id}: No created campaign found", "", LogCodes.Error);
                }
            }

            return action;
        }
    }
}

La clase está cubierta al 50%
¿Eres capaz de sacar lo que falta de cubrir?


Estos son los test que hay ahora mismo:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;

using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using FluentAssertions;
using Infrastructure;
using MarketplaceCommunicator.Models;
using MarketplaceCommunicator.ResultProcessors;
using MarketplaceCommunicator.Test.Factories;
using Microsoft.Extensions.Options;
using Moq;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Net.Http;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.ServiceBus.Interfaces;

namespace MarketplaceCommunicator.Test.ResultProccesors
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ProcessFeedStockCampaignUnitTest_L0
    {
        protected readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
        protected readonly Mock<IRequestRepository> _requestRepository;
        protected readonly Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        protected readonly Mock<ICampaignGroupRepository> _campaignGroupRepository;
        protected readonly Mock<ICampaignOfferRepository> _campaignOfferRepository;
        private readonly Mock<IFlatFileCosmosDBServices> _flatFileCosmosDBServices;
        protected readonly IOptions<ServiceSettings> _serviceSettings;
        protected readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;
        protected readonly Mock<IOwnerRepository> _ownerRepository;
        private readonly Mock<IBatchRepository> _batchRepository;
        private readonly Mock<IHttpClientFactory> _httpClientFactory;
        protected readonly Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> _campaignsTopicSender;        
        protected readonly Mock<IBatchServiceBusSender> _batchsTopicSender;

        private readonly Mock<ProcessFeedOtherCampaignOperations> _processFeedStockCampaign;

        public ProcessFeedStockCampaignUnitTest_L0()
        {
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>(MockBehavior.Strict);
            _plasmaLogger = new Mock<IPlasmaLogger>(MockBehavior.Strict);
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>(MockBehavior.Strict);
            _requestRepository = new Mock<IRequestRepository>(MockBehavior.Strict);            
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
            _campaignGroupRepository = new Mock<ICampaignGroupRepository>(MockBehavior.Strict);
            _campaignOfferRepository = new Mock<ICampaignOfferRepository>(MockBehavior.Strict);
            _flatFileCosmosDBServices = new Mock<IFlatFileCosmosDBServices>(MockBehavior.Strict);
            _serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>(MockBehavior.Strict);
            _ownerRepository = new Mock<IOwnerRepository>(MockBehavior.Strict);
            _batchRepository = new Mock<IBatchRepository>(MockBehavior.Strict);
            _httpClientFactory = new Mock<IHttpClientFactory>(MockBehavior.Strict);
            _campaignsTopicSender = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>(MockBehavior.Strict);            
            _batchsTopicSender = new Mock<IBatchServiceBusSender>(MockBehavior.Strict);

            _processFeedStockCampaign = new Mock<ProcessFeedOtherCampaignOperations>(
                                                            _campaignRepository.Object,
                                                            _plasmaLogger.Object,
                                                            _countryDelegationRepository.Object,
                                                            _requestRepository.Object,
                                                            _campaignCosmosDBServices.Object,
                                                            _campaignGroupRepository.Object,
                                                            _campaignOfferRepository.Object,
                                                            _flatFileCosmosDBServices.Object,
                                                            _serviceSettings,
                                                            _serviceBusMessageRepository.Object,
                                                            _batchRepository.Object,
                                                            _httpClientFactory.Object,
                                                            _campaignsTopicSender.Object,
                                                            _batchsTopicSender.Object)
            {
                CallBase = true
            };

            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
            _processFeedStockCampaign.Setup(x => x.WriteLogHelper(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<LogCodes>()));
        }

        private void DefaultConfig()
        {
            _processFeedStockCampaign.Setup(x => x.GetCampaignGroupsReal(It.IsAny<int>(), It.IsAny<int>())).Returns(CampaignGroupSubmissionFactory.NewListCampaignGroupSubmission());
            _requestRepository.Setup(x => x.GetBySubmissionIdAsync(It.IsAny<int>())).ReturnsAsync(new List<RequestSQL> { new RequestSQL() { Id = 1, EntityType = EntityTypeEnum.Campaign, EntityId = "1", CountryDelegation = new CountryDelegationSQL() { Id = 5 } } });
            //_processFeedStockCampaign.Setup(x => x.GetErrorsByIdentification(It.IsAny<SubmissionResult>(), It.IsAny<CampaignGroupSubmission>())).Returns(new List<MarketplaceResultLine>());
            _processFeedStockCampaign.Setup(x => x.ProcessCampaignOtherOperation(It.IsAny<SubmissionResult>(), It.IsAny<List<ProcessBusBase>>(), It.IsAny<List<CampaignGroupSubmission>>(), It.IsAny<RequestTypeEnum>(), It.IsAny<string>(), It.IsAny<CampaignGroupSubmission>(), It.IsAny<int>(), It.IsAny<List<CampaignGroupSubmission.CampaignSubmission>>(), It.IsAny<bool>()));
            _processFeedStockCampaign.Setup(x => x.CreateOrdersIfMock(It.IsAny<List<CampaignGroupSubmission.CampaignSubmission>>())).Returns(Task.CompletedTask);
            _processFeedStockCampaign.Setup(x => x.UpdateErrorResponseFlatFile(It.IsAny<SubmissionResult>())).Returns(Task.CompletedTask);
            _processFeedStockCampaign.Setup(x => x.StoreSubmitCampaignResult(It.IsAny<ProcessSubmissionData>(), It.IsAny<List<ProcessBusBase>>(), It.IsAny<ActionEvolution>(), It.IsAny<string>(), It.IsAny<int>())).Returns(Task.FromResult(true));
        }

        [Fact]
        public async Task Run_WithSubmissionResultData_ShouldWork()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();            

            DefaultConfig();

            // Act
            await _processFeedStockCampaign.Object.Run(submissionResult);

            // Assert            
            _processFeedStockCampaign.Verify(x => x.GetCampaignGroupsReal(It.IsAny<int>(), It.IsAny<int>()), Times.Once);
            _requestRepository.Verify(x => x.GetBySubmissionIdAsync(It.IsAny<int>()), Times.Once);
            //_processFeedStockCampaign.Verify(x => x.GetErrorsByIdentification(It.IsAny<SubmissionResult>(), It.IsAny<CampaignGroupSubmission>()), Times.Never);
            _processFeedStockCampaign.Verify(x => x.ProcessCampaignOtherOperation(It.IsAny<SubmissionResult>(), It.IsAny<List<ProcessBusBase>>(), It.IsAny<List<CampaignGroupSubmission>>(), It.IsAny<RequestTypeEnum>(), It.IsAny<string>(), It.IsAny<CampaignGroupSubmission>(), It.IsAny<int>(), It.IsAny<List<CampaignGroupSubmission.CampaignSubmission>>(), It.IsAny<bool>()), Times.Once);
            _processFeedStockCampaign.Verify(x => x.CreateOrdersIfMock(It.IsAny<List<CampaignGroupSubmission.CampaignSubmission>>()), Times.Never);
            _processFeedStockCampaign.Verify(x => x.UpdateErrorResponseFlatFile(It.IsAny<SubmissionResult>()), Times.Never);
            _processFeedStockCampaign.Verify(x => x.StoreSubmitCampaignResult(It.IsAny<ProcessSubmissionData>(), It.IsAny<List<ProcessBusBase>>(), It.IsAny<ActionEvolution>(), It.IsAny<string>(), It.IsAny<int>()), Times.Once);
        }

        [Fact]
        public void GetCampaignGroupsReal_WithData_ShouldReturnCampaignGroupSubmissionList()
        {
            // Arrange     
            List<CampaignGroupSubmission.CampaignSubmission> campaignsSQLToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();
            _campaignGroupRepository.Setup(x => x.GetCampaignGroupSubmissionBySubmissionId(It.IsAny<int>(), It.IsAny<int>())).Returns(CampaignGroupSubmissionFactory.NewListCampaignGroupSubmission());

            // Act
            var result = _processFeedStockCampaign.Object.GetCampaignGroupsReal(12, 5);

            // Assert 
            result.Should().BeOfType<List<CampaignGroupSubmission>>();
            _campaignGroupRepository.Verify(x => x.GetCampaignGroupSubmissionBySubmissionId(It.IsAny<int>(), It.IsAny<int>()), Times.Once);
        }

        [Theory]
        [InlineData(34, false)]
        [InlineData(21, false)]
        [InlineData(1, false)]
        [InlineData(1, true)]

        public void ProcessCampaignUpdateStock_WithParameters_ShouldRNotThrowException(int requestTypeCode, bool createAutoOrder)
        {
            RequestTypeEnum requestType = RequestTypeEnum.New(requestTypeCode);
            // Arrange 
            var submissionResult = new SubmissionResult() { Locale = "ES", Requests = new List<SubmissionSimply.RequestSubmissionSimply>() };
            List<ProcessBusBase> busCampaigns =  new List<ProcessBusBase>();
            List<CampaignGroupSubmission> campaignGroupsSQLProcessed = new List<CampaignGroupSubmission>();            
            string errorDetail = "";
            CampaignGroupSubmission campaignGroupSQL = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();
            int countryDelegationId = 5;
            List<CampaignGroupSubmission.CampaignSubmission> campaignsToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>() ;            

            //Act
            Action act = ()=>  _processFeedStockCampaign.Object.ProcessCampaignOtherOperation(submissionResult, busCampaigns, campaignGroupsSQLProcessed, requestType, errorDetail, campaignGroupSQL, countryDelegationId, campaignsToCreateOrder, createAutoOrder);

            //Assert 
            act.Should().NotThrow<Exception>();
        }

    }
}
