Teniendo esto en mi clase con los tests:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using Infrastructure;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator.Models;
using Microsoft.Extensions.Options;
using Moq;
using System.Collections.Generic;
using System;
using System.Diagnostics.CodeAnalysis;
using System.Net.Http;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using System.Threading.Tasks;
using FluentAssertions;
using MarketplaceCommunicator.ResultProcessors;
using MarketplaceCommunicator.Test.Factories;
using Omega.Business.Base.Enums;
using Microsoft.Extensions.Configuration;
using Moq.Protected;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using MarketplaceHelper.Models;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using System.Linq;

namespace MarketplaceCommunicator.Test.ResultProccesors
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ProcessFeedCampaignTest_L0
    {
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
        private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Mock<ICampaignGroupRepository> _campaignGroupRepository;
        private readonly Mock<ICampaignParentRepository> _campaignParentRepository;
        private readonly Mock<ICampaignOfferRepository> _campaignOfferRepository;
        private readonly Mock<IFlatFileCosmosDBServices> _flatFileCosmosDBServices;
        private readonly Mock<IOptions<ServiceSettings>> _serviceSettings;
        private readonly Mock<IMailsService> _mailsService;
        private readonly Mock<IConfiguration> _configuration;
        private readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;
        private readonly Mock<IBatchRepository> _batchRepository;
        private readonly Mock<IHttpClientFactory> _httpClientFactory;
        private readonly Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> _serviceBusGeneric;
        private readonly Mock<IBatchServiceBusSender> _batchServiceBusSender;

        private readonly Mock<ProcessFeedCampaign> _processFeedCampaign;

        public ProcessFeedCampaignTest_L0()
        {
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>(MockBehavior.Strict);
            _plasmaLogger = new Mock<IPlasmaLogger>(MockBehavior.Strict);
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
            _campaignGroupRepository = new Mock<ICampaignGroupRepository>(MockBehavior.Strict);
            _campaignOfferRepository = new Mock<ICampaignOfferRepository>(MockBehavior.Strict);
            _flatFileCosmosDBServices = new Mock<IFlatFileCosmosDBServices>(MockBehavior.Strict);
            _serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>(MockBehavior.Strict);
            _batchRepository = new Mock<IBatchRepository>(MockBehavior.Strict);
            _serviceBusGeneric = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>(MockBehavior.Strict);
            _batchServiceBusSender = new Mock<IBatchServiceBusSender>(MockBehavior.Strict);
            _serviceSettings = new Mock<IOptions<ServiceSettings>>(MockBehavior.Strict);
            _countryDelegationRepository= new Mock<ICountryDelegationRepository>(MockBehavior.Strict);
            _campaignParentRepository = new Mock<ICampaignParentRepository>(MockBehavior.Strict);
            _mailsService = new Mock<IMailsService>(MockBehavior.Strict);
            _configuration = new Mock<IConfiguration>(MockBehavior.Strict);
            _httpClientFactory = new Mock<IHttpClientFactory>(MockBehavior.Strict);

            _processFeedCampaign = new Mock<ProcessFeedCampaign>(
                _campaignRepository.Object,
                _plasmaLogger.Object,
                _countryDelegationRepository.Object,
                _campaignCosmosDBServices.Object,
                _campaignGroupRepository.Object,
                _campaignParentRepository.Object,
                _campaignOfferRepository.Object,
                _flatFileCosmosDBServices.Object,
                _serviceSettings.Object,
                _mailsService.Object,
                _configuration.Object,
                _serviceBusMessageRepository.Object,
                _batchRepository.Object,
                _httpClientFactory.Object,
                _serviceBusGeneric.Object,
                _batchServiceBusSender.Object
            );

            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
        }

        [Fact]
        public async Task Run_ShouldHandleCampaignGroupProcessing()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            // Act
            Func<Task> act = async () => await _processFeedCampaign.Object.Run(submissionResult);

            // Assert
            await act.Should().NotThrowAsync();
        }

        [Fact]
        public async Task Run_WhenCampaignGroupsAreNull_ShouldLog()
        {
            // Arrange
            var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            _processFeedCampaign
                .Protected()
                .Setup<List<CampaignGroupSubmission>>(nameof(ProcessFeedCampaignBase.GetCampaignGroupsReal), ItExpr.IsAny<int>(), ItExpr.IsAny<int>())
                .Returns((List<CampaignGroupSubmission>)null);

            // Act
            await _processFeedCampaign.Object.Run(submissionResult);

            // Assert
            _plasmaLogger.Verify();
        }

        [Fact]
        public async Task Run_WhenCheckingErrorSkus_ShouldCatchException()
        {
            // Arrange
            var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
            var groupList = new List<CampaignGroupSubmission>();

            _processFeedCampaign
                .Protected()
                .Setup<List<CampaignGroupSubmission>>(nameof(ProcessFeedCampaignBase.GetCampaignGroupsReal), submissionResult.SubmissionId, submissionResult.CountryDelegationId)
                .Returns(groupList);

            _processFeedCampaign
                .Protected()
                .Setup<FeedStatus>(nameof(ProcessFeedCampaign.CheckErrorSkus), submissionResult, groupList, FeedStatus.ProcessedOK)
                .Throws(new Exception("Fake cosmos error"));

            // Act
            await _processFeedCampaign.Object.Run(submissionResult);

            // Assert
            _plasmaLogger.Verify();
        }

        [Fact]
        public void FillObjectsProcessResultFeed_ShouldSetPublishedStatus_WhenNoErrors()
        {
            // Arrange
            var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
            submissionResult.Update = false;
            var campaignSubmission = GetCampaignsSubmission();
            var campaignGroupSubmission = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();

            // Añadir CountryDelegation correspondiente
            campaignGroupSubmission.CampaignGroupCountryDelegation = new List<CampaignGroupFeeds.CountryDelegationFeed>
            {
                new()
                {
                    CountryDelegationId = submissionResult.CountryDelegationId
                }
            };

            List<MarketplaceResultLine> errors = new(); // no errors
            List<MarketplaceResultLine> warnings = new(); // no warnings

            var feedStatus = FeedStatus.ProcessedKO; // initial value, must change
            CampaignMarketplaceStatus status;
            CampaignMessage busMessage;
            string errorDetail;
            int publishedOK = 0;

            // Act
            _processFeedCampaign.Object.FillObjectsProcessResultFeed(
                submissionResult,
                out status,
                ref feedStatus,
                out busMessage,
                out publishedOK,
                out errorDetail,
                errors,
                warnings,
                campaignSubmission,
                campaignGroupSubmission
            );

            // Assert
            var countryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation.Single(x => x.CountryDelegationId == submissionResult.CountryDelegationId);

            status.Should().Be(CampaignMarketplaceStatus.Published);
            feedStatus.Should().Be(FeedStatus.ProcessedOK);
            publishedOK.Should().Be(1);
            errorDetail.Should().BeEmpty();
            countryDelegation.PublicationStatus.Should().Be(CampaignMarketplaceStatus.Published.ToString());
            countryDelegation.PublicationErrorDetail.Should().BeEmpty();
            countryDelegation.SubmissionError.Should().BeEmpty();
            countryDelegation.PublicationDate.Should().NotBeNull();

            busMessage.Should().NotBeNull();
            busMessage.Action.Should().Be(CampaignActions.PublishCampaignMarketplace.ToString());
            busMessage.CampaignStatus.Should().Be(CampaignMarketplaceStatus.Published.ToString());
        }



        private CampaignGroupSubmission.CampaignSubmission GetCampaignsSubmission()
        {
            return new CampaignGroupSubmission.CampaignSubmission()
            {
                CampaignCountryId = "1234",
                GroupSKU = "1234",
                Id = 1,
                LaunchDate = DateTime.Now,
                Owner = "LDA",
                OmegaId = "1234",
                ValidationStatus = CampaignStatus.Created.ToString()
            };
        }
    }
}


Por qué el test Run_WhenCheckingErrorSkus_ShouldCatchException pasa correctamente y FillObjectsProcessResultFeed_ShouldSetPublishedStatus_WhenNoErrors no entra en el método FillObjectsProcessResultFeed? He puesto un punto de interrupción en la primera línea del método FillObjectsProcessResultFeed pero no entra