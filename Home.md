Muy atento ahora. Hemos cubierto la clase ProcessFeedOtherCampaignOperations y al final la clase de test ha quedado así:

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
using MarketplaceHelper.Models;
using Ald.OmegaAdmin.Business.Model;
using MarketplaceWebService.Attributes;
using MarketplaceWebServiceProducts.Model;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using RepositorySQLServer.Repositories;
using DocumentFormat.OpenXml.Office2010.Excel;
using DocumentFormat.OpenXml.Spreadsheet;
using System.Linq;
using System.Reflection;
using static Ald.Omega.Dispatcher.Domain.CampaignGroupFeeds;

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
            List<ProcessBusBase> busCampaigns = new List<ProcessBusBase>();
            List<CampaignGroupSubmission> campaignGroupsSQLProcessed = new List<CampaignGroupSubmission>();
            string errorDetail = "";
            CampaignGroupSubmission campaignGroupSQL = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();
            int countryDelegationId = 5;
            List<CampaignGroupSubmission.CampaignSubmission> campaignsToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();

            //Act
            Action act = () => _processFeedStockCampaign.Object.ProcessCampaignOtherOperation(submissionResult, busCampaigns, campaignGroupsSQLProcessed, requestType, errorDetail, campaignGroupSQL, countryDelegationId, campaignsToCreateOrder, createAutoOrder);

            //Assert 
            act.Should().NotThrow<Exception>();
        }

        [Fact]
        public async Task Run_ShouldHandleEdgeCasesAndProcessRequestsCorrectly()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            _campaignGroupRepository.Setup(x => x.GetCampaignGroupSubmissionBySubmissionId(It.IsAny<int>(), It.IsAny<int>())).Returns(CampaignGroupSubmissionFactory.NewListCampaignGroupSubmission());

            DefaultConfig();

            // Act
            await _processFeedStockCampaign.Object.Run(submissionResult);

            // Assert
            _requestRepository.Verify(x => x.GetBySubmissionIdAsync(It.IsAny<int>()), Times.Once);
        }

        [Fact]
        public void Run_WhenCampaignGroupIsNull_ShouldExit()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            _requestRepository.Setup(x => x.GetBySubmissionIdAsync(It.IsAny<int>()))
                .ReturnsAsync((List<RequestSQL>)null);

            DefaultConfig();

            // Act
            Func<Task> act = async () => await _processFeedStockCampaign.Object.Run(submissionResult);

            // Assert
            _requestRepository.Verify(x => x.GetBySubmissionIdAsync(It.IsAny<int>()), Times.Never);
            act.Should().ThrowAsync<InvalidOperationException>();
        }

        [Fact]
        public async Task CreateOrdersIfMock_WhenListIsNull_ShouldDoNothing()
        {
            // Arrange
            List<CampaignGroupSubmission.CampaignSubmission> campaignsSQLToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();

            // Act
            await _processFeedStockCampaign.Object.CreateOrdersIfMock(campaignsSQLToCreateOrder);

            // Assert
            _plasmaLogger.Verify(p => p.WriteLog(
                            It.IsAny<string>(),
                            It.IsAny<LogCodes>(),
                            It.IsAny<string>(),
                            It.IsAny<string>(),
                            It.IsAny<string>()), Times.Never);
        }

        [Fact]
        public void ProcessCampaignOtherOperation_WhenException_ShouldThrow()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            // Act
            Action act = () => _processFeedStockCampaign.Object.ProcessCampaignOtherOperation(It.IsAny<SubmissionResult>(), It.IsAny<List<ProcessBusBase>>(), It.IsAny<List<CampaignGroupSubmission>>(), It.IsAny<RequestTypeEnum>(), It.IsAny<string>(), null, It.IsAny<int>(), It.IsAny<List<CampaignGroupSubmission.CampaignSubmission>>(), It.IsAny<bool>());

            // Assert
            _requestRepository.Verify(x => x.GetBySubmissionIdAsync(It.IsAny<int>()), Times.Never);
            act.Should().Throw<ArgumentException>();

            // Act
            act = () => _processFeedStockCampaign.Object.ProcessCampaignOtherOperation(It.IsAny<SubmissionResult>(), It.IsAny<List<ProcessBusBase>>(), It.IsAny<List<CampaignGroupSubmission>>(), It.IsAny<RequestTypeEnum>(), It.IsAny<string>(), new CampaignGroupSubmission(), It.IsAny<int>(), It.IsAny<List<CampaignGroupSubmission.CampaignSubmission>>(), It.IsAny<bool>());

            // Assert
            _requestRepository.Verify(x => x.GetBySubmissionIdAsync(It.IsAny<int>()), Times.Never);
            act.Should().Throw<ArgumentException>();
        }

        [Theory]
        [MemberData(nameof(GetRequestTypeToActionData))]
        public void ProcessCampaignOtherOperation_ShouldSetExpectedAction(RequestTypeEnum requestType, CampaignActions expectedAction)
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
            var busCampaigns = ServiceBusFactory.NewProcessBusBaseList();
            var campaignGroupsSQLProcessed = CampaignGroupSubmissionFactory.NewListCampaignGroupSubmission();
            var campaignGroupSubmission = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();
            var campaignSubmission = GetCampaignsSubmission();
            var countryDelegationId = campaignGroupSubmission.CampaignGroupCountryDelegation.First().CountryDelegationId;

            var campaignGroupCountryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation.SingleOrDefault(x => x.CountryDelegationId == countryDelegationId);
            var currentStatus = CampaignMarketplaceStatus.New(campaignGroupCountryDelegation.PublicationStatus);

            _processFeedStockCampaign.Object.ProcessCampaignOtherOperation(submissionResult, busCampaigns, campaignGroupsSQLProcessed, requestType, It.IsAny<string>(), campaignGroupSubmission, countryDelegationId, campaignSubmission);

            // Assert
            switch (expectedAction)
            {
                case CampaignActions.UpdateCampaignMarketplace:
                case CampaignActions.CloseOperation:
                    campaignGroupCountryDelegation.PublicationStatus.Should().Be(currentStatus.ToString());
                    break;
                case CampaignActions.UpdateStock:
                    var expectedStatus = (currentStatus == CampaignMarketplaceStatus.UpdatingStock ||
                                          currentStatus == CampaignMarketplaceStatus.UpdatingStockNewCampaign)
                                        ? CampaignMarketplaceStatus.Published.ToString()
                                        : currentStatus.ToString();

                    campaignGroupCountryDelegation.PublicationStatus.Should().Be(expectedStatus);
                    break;
            }
        }

        [Theory]
        [MemberData(nameof(GetManageCancelCampaignTestData))]
        public void ManageCancelCampaign_ShouldSetCorrectPublicationStatusAndDate(
            CampaignMarketplaceStatus currentStatus,
            string errorDetail,
            string expectedPublicationStatus,
            bool shouldSetCancelDate)
        {
            // Arrange
            var delegation = new CampaignGroupFeeds.CountryDelegationFeed();

            // Act
            _processFeedStockCampaign.Object.ManageCancelCampaign(errorDetail, delegation, currentStatus);

            // Assert
            delegation.PublicationStatus.Should().Be(expectedPublicationStatus);

            if (shouldSetCancelDate)
                delegation.CancelPublicationDate.Should().NotBeNull();
            else
                delegation.CancelPublicationDate.Should().BeNull();
        }

        [Theory]
        [InlineData(null, true, "Published", true)]                   // success, create order
        [InlineData("", true, "Published", true)]                     // success with empty error
        [InlineData("Some error", true, "PublishingError", false)]    // error case, no order
        [InlineData(null, false, "Published", false)]                 // createAutoOrder already false
        public void ManageSubmitCampaignInAGroup_ShouldBehaveAsExpected(
            string errorDetail,
            bool initialCreateAutoOrder,
            string expectedStatus,
            bool expectOrderCreated)
        {
            // Arrange
            var delegation = new CountryDelegationFeed();
            var campaign = new CampaignGroupSubmission.CampaignSubmission
            {
                ValidationStatus = CampaignStatus.Created.ToString()
            };

            var campaignGroupSubmission = new CampaignGroupSubmission
            {
                Campaigns = new List<CampaignGroupSubmission.CampaignSubmission> { campaign }
            };

            var campaignsToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();
            var createAutoOrder = initialCreateAutoOrder;

            // Act
            var result = _processFeedStockCampaign.Object.ManageSubmitCampaignInAGroup(
                errorDetail,
                campaignGroupSubmission,
                campaignsToCreateOrder,
                ref createAutoOrder,
                delegation,
                CampaignMarketplaceStatus.PublishingPendingToProcess);

            // Assert
            result.Should().Be(CampaignActions.PublishCampaignMarketplace);
            delegation.PublicationStatus.Should().Be(expectedStatus);

            if (expectedStatus == CampaignMarketplaceStatus.Published.ToString())
                delegation.PublicationDate.Should().NotBeNull();
            else
                delegation.PublicationDate.Should().BeNull();

            campaignsToCreateOrder.Count.Should().Be(expectOrderCreated ? 1 : 0);
        }



        private List<CampaignGroupSubmission.CampaignSubmission> GetCampaignsSubmission()
        {
            return new List<CampaignGroupSubmission.CampaignSubmission>()
            {
                new CampaignGroupSubmission.CampaignSubmission()
                {
                    CampaignCountryId = "1234",
                    GroupSKU = "1234",
                    Id = 1,
                    LaunchDate = DateTime.Now,
                    Owner = "LDA",
                    OmegaId = "1234",
                    ValidationStatus = CampaignStatus.Created.ToString()
                }
            };
        }

        public static IEnumerable<object[]> GetRequestTypeToActionData()
        {
            yield return new object[] { RequestTypeEnum.ChangePrice, CampaignActions.UpdateCampaignMarketplace };
            yield return new object[] { RequestTypeEnum.CampaignCloseOperation, CampaignActions.CloseOperation };
            yield return new object[] { RequestTypeEnum.ChangeStockCancelOrder, CampaignActions.UpdateStock };
            yield return new object[] { RequestTypeEnum.ChangeStockDecrease, CampaignActions.UpdateStock };
            yield return new object[] { RequestTypeEnum.ChangeStockIncrease, CampaignActions.UpdateStock };
            yield return new object[] { RequestTypeEnum.ChangeStockNewOrder, CampaignActions.UpdateStock };
        }

        public static IEnumerable<object[]> GetManageCancelCampaignTestData()
        {
            yield return new object[]
            {
                CampaignMarketplaceStatus.CancellationRequested,
                "",
                CampaignMarketplaceStatus.Cancelled.ToString(),
                true
            };
            yield return new object[]
            {
                CampaignMarketplaceStatus.CancellationRequested,
                "error",
                CampaignMarketplaceStatus.CancelError.ToString(),
                false
            };
            yield return new object[]
            {
                CampaignMarketplaceStatus.Published,
                "",
                CampaignMarketplaceStatus.Published.ToString(),
                false
            };
            yield return new object[]
            {
                CampaignMarketplaceStatus.UpdatingStock,
                "error",
                CampaignMarketplaceStatus.UpdatingStock.ToString(),
                false
            };
        }

    }
}
