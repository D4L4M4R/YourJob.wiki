using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using FluentAssertions;
using Infrastructure;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator.Models;
using MarketplaceCommunicator.ResultProcessors;
using MarketplaceCommunicator.Test.Factories;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Base.Enums;
using RepositorySQLServer.Repositories;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;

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
                _campaignRepository.Object,
                _plasmaLogger.Object,
                _countryDelegationRepository.Object,
                _campaignCosmosDBServices.Object,
                _campaignGroupRepository.Object,
                _campaignOfferRepository.Object,
                _flatFileCosmosDBServices.Object,
                _serviceSettings.Object,
                _mailsService.Object,
                _configuration.Object,
                _serviceBusMessageRepository.Object,
                _batchRepository.Object,
                _serviceBusGeneric.Object,
                _batchServiceBusSender.Object)
            {
                CallBase = true
            };

            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
        }

        [Fact]
        public async Task Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            _campaignOfferRepository.Setup(x => x.GetBySubmissionId(12, 5)).ReturnsAsync(new List<CampaignOfferSQL>());

            // Act
            await _processFeedCampaignOffer.Object.Run(submissionResult);

            // Assert
            _plasmaLogger.Verify();
        }

        [Theory]
        [InlineData(true)]
        [InlineData(false)]
        public async Task Run_WhenNoErrors_ShouldSetPublishedStatus(bool update)
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
            submissionResult.Update = update;

            var owner = new OwnerSQL("ES", "es-ES", "ES", "ES", "ES");
            var campaignParent = new CampaignParentSQL(2000, "2000-2002", "brand", "modelName", "bodyStyle", 1900, 100, "100", "Manual", "Gasoil", "FWD", owner, "111");

            var car = new CarSQL("EngineType", "Configuration", "Black", "White", campaignParent);

            var offerId = 5;
            var campaignOffer = new CampaignOfferSQL
            {
                Id = offerId,
                InternalCampaignId = 5,
                Status = CampaignOfferStatusEnum.Published.ToString(),
                Campaign = new CampaignSQL("1", 1, "1", country: new CountrySQL(), 
                                          campaignGroup: new CampaignGroupSQL(car, "1111HHH", true, false, "SKU", "CATEGORY"), 
                                          InfrastructureConstants.EUR)
            };

            var campaignOffers = new List<CampaignOfferSQL> {
                campaignOffer
            };

            _campaignOfferRepository
                .Setup(x => x.GetBySubmissionId(It.IsAny<int>(), It.IsAny<int>()))
                .ReturnsAsync(campaignOffers);

            // Act
            await _processFeedCampaignOffer.Object.Run(submissionResult);

            // Assert
            campaignOffer.Status.Should().Be(CampaignOfferStatusEnum.Published.ToString());
            _plasmaLogger.Verify();
        }
    }
}
