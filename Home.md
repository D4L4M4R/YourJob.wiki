using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using Castle.Core.Configuration;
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

            _processFeedCampaign = new Mock<ProcessFeedCampaign>(
                _campaignRepository.Object,
                _plasmaLogger.Object,
                _campaignCosmosDBServices.Object,
                _campaignGroupRepository.Object,
                _campaignOfferRepository.Object,
                _flatFileCosmosDBServices.Object,
                _serviceBusMessageRepository.Object,
                _batchRepository.Object,
                _serviceBusGeneric.Object,
                _batchServiceBusSender.Object,
                _serviceSettings.Object
                );
        }

        [Fact]
        public async Task Run_ShouldHandleCampaignGroupProcessing()
        {
            // Arrange
            var campaignSubmission = GetCampaignsSubmission();
            var campaignGroupSubmission = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();

            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            // Act
            Func<Task> act = async () => await _processFeedCampaign.Object.Run(submissionResult);

            // Assert
            await act.Should().NotThrowAsync();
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
    }
}