using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase;
using Ald.Omega.PlasmaLogger.Interfaces;
//using Ald.OmegaAdmin.Business.Model;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using Infrastructure;
using MarketplaceCommunicator.Helpers;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Base.Enums;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using RepositoryCosmosDB.Models;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using static Ald.Omega.Dispatcher.Domain.CampaignGroupFeeds;

namespace MarketplaceCommunicator.Test.Helpers
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ProcessResultCampaignTest_L0
    {
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosServices;
        private readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;
        private readonly Mock<IOwnerRepository> _ownerRepository;
        private readonly Mock<IBatchRepository> _batchRepository;
        private readonly Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> _serviceBusGeneric;
        private readonly Mock<IBatchServiceBusSender> _batchServiceBusSender;
        private readonly Mock<IOptions<ServiceSettings>> _serviceSettings;

        private readonly Mock<ProcessResultCampaign> _processResultCampaign;

        public ProcessResultCampaignTest_L0()
        {
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>(MockBehavior.Strict);
            _plasmaLogger = new Mock<IPlasmaLogger>(MockBehavior.Strict);
            _campaignCosmosServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
            _serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>(MockBehavior.Strict);
            _ownerRepository = new Mock<IOwnerRepository>(MockBehavior.Strict);
            _batchRepository = new Mock<IBatchRepository>(MockBehavior.Strict);
            _serviceBusGeneric = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>(MockBehavior.Strict);
            _batchServiceBusSender = new Mock<IBatchServiceBusSender>(MockBehavior.Strict);
            _serviceSettings = new Mock<IOptions<ServiceSettings>>(MockBehavior.Strict);

            _processResultCampaign = new Mock<ProcessResultCampaign>(
                _campaignRepository.Object,
                _plasmaLogger.Object,
                _campaignCosmosServices.Object,
                _serviceBusMessageRepository.Object,
                _ownerRepository.Object,
                _batchRepository.Object,
                _serviceBusGeneric.Object,
                _batchServiceBusSender.Object,
                _serviceSettings.Object
            )
            {
                CallBase = true
            };

            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
        }

        [Fact]
        public async Task SendCampaignBus_WhenSendSucceeds_ShouldSaveServiceBusMessage()
        {
            // Arrange
            var id = 1;
            var campaignCountryId = "ES";
            var ownerCode = "ES";
            var countryCode = "ES";
            var launchDate = DateTime.UtcNow;
            var dueDate = DateTime.UtcNow.AddDays(3);
            var omegaId = "OMEGA123";
            var groupSKU = "SKU123";
            var parentSKU = "PSKU123";
            var ownerSubscriptionFilter = "FILTER";
            var campaignGroupId = 1;
            var errorDetail = "errorDetail";
            var validationStatus = "OK";

            var campaignFeed = new CampaignGroupFeeds.CampaignFeed(omegaId, id, campaignCountryId, ownerCode, ownerSubscriptionFilter, countryCode, groupSKU, campaignGroupId, errorDetail, launchDate, dueDate, parentSKU, validationStatus);
            var settings = new ServiceSettings { SendServiceBusMessage = true };

            _serviceSettings.Setup(x => x.Value).Returns(settings);

            _serviceBusGeneric
                .Setup(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>())).ReturnsAsync(new Response() { result = true });

            _serviceBusMessageRepository
                .Setup(x => x.AddNewServiceBusMessageDataAsync(It.IsAny<ServiceBusMessageData>()))
                .Returns(Task.CompletedTask)
                .Verifiable();

            // Act
            var result = await _processResultCampaign.Object.SendCampaignBus(campaignFeed, "error", 1, "status");

            // Assert
            result.Should().BeTrue();
            _serviceBusMessageRepository.Verify();
        }

        [Fact]
        public async Task ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog()
        {
            // Arrange
            var campaign = GetCampaign();
            var campaignSQL = GetCampaignSQL();
            var campaignGroupFeed = new CampaignGroupFeeds()
            {
                CampaignGroupCountryDelegation = new List<CountryDelegationFeed>() { new CountryDelegationFeed() { CountryDelegationId = 1, } },
                Campaigns = new List<CampaignFeed>()
                {
                    new CampaignFeed("1234", 1, "1", "ES", "ES", "ES", "", 1, "", null, null, "", "Created")
                }
            };

            _campaignRepository
                .Setup(x => x.SaveCampaignProcessFeedErrorResult(
                    It.IsAny<CampaignGroupFeeds>(),
                    It.IsAny<CampaignFeed>(),
                    out It.Ref<List<int>>.IsAny,
                    out It.Ref<List<int>>.IsAny,
                    It.IsAny<int>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<ActionEvolution>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<int?>()
                ));

            _campaignCosmosServices
                .Setup(x => x.UpdateCampaign(campaign, "1"))
                .Returns(Task.FromResult(new Campaign()));

            var action = ActionEvolution.New("error-processing-images");

            // Act
            await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error", false, action, 1, fromImages: true);

            // Assert
            _campaignCosmosServices.Verify(x => x.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>()), Times.Once);
        }

        private Campaign GetCampaign()
        {
            return new Campaign()
            {
                Id = "1",
                CountrySource = "ES",
                CampaignId = "12345",
                Currency = "EUR",
                ActualStock = 1,
                CountryDelegationId = "1",
            };
        }

        private CampaignSQL GetCampaignSQL()
        {
            var cg = new CampaignGroupSQL()
            {
                Car = new CarSQL("-", "-", "-", "-",
                        new CampaignParentSQL()
                        {
                            Cars = new List<CarSQL> { new CarSQL("-", "-", "-", "-", new CampaignParentSQL())
                            {
                                Groups = new List<CampaignGroupSQL>()
                                {
                                    new CampaignGroupSQL()
                                }
                            }}
                        }),
                Campaigns = new List<CampaignSQL>()
                    {
                        new CampaignSQL()
                    }
            };
            var country = new CountrySQL();
            return new CampaignSQL("1234", 1, "1234", country: country, campaignGroup: cg, InfrastructureConstants.EUR)
            {
                Id = 1
            };
        }
    }
}
