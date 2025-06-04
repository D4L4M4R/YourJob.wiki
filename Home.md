Me sigue dando el mismo mensaje:


Message: 
Did not expect any exception, but found System.ArgumentException: Can not instantiate proxy of class: MarketplaceCommunicator.ResultProcessors.ProcessFeedCampaignOffer.
Could not find a constructor that would match given arguments:
Moq.Mock`1[RepositorySQLServer.Repositories.ICampaignRepository]
Moq.Mock`1[Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger]
Moq.Mock`1[Ald.Omega.Dispatcher.Domain.ICountryDelegationRepository]
Moq.Mock`1[CosmosDBServices.CampaignServices.ICampaignCosmosDBServices]
Moq.Mock`1[Ald.Omega.Dispatcher.Domain.ICampaignGroupRepository]
Moq.Mock`1[Ald.Omega.Dispatcher.Domain.ICampaignOfferRepository]
Moq.Mock`1[CosmosDBServices.FlatFileServices.IFlatFileCosmosDBServices]
Moq.Mock`1[Microsoft.Extensions.Options.IOptions`1[Infrastructure.ServiceSettings]]
Moq.Mock`1[MarketplaceCommunicator.Interfaces.IMailsService]
Moq.Mock`1[Microsoft.Extensions.Configuration.IConfiguration]
Moq.Mock`1[Ald.Omega.Dispatcher.Domain.IServiceBusMessageRepository]
Moq.Mock`1[Ald.Omega.Dispatcher.Domain.IBatchRepository]
Moq.Mock`1[Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric]
Moq.Mock`1[MarketplaceCommunicator.IBatchServiceBusSender]
 (Parameter 'constructorArguments')
 ---> System.MissingMethodException: Constructor on type 'Castle.Proxies.ProcessFeedCampaignOfferProxy' not found.
   at System.RuntimeType.CreateInstanceImpl(BindingFlags bindingAttr, Binder binder, Object[] args, CultureInfo culture)
   at Castle.DynamicProxy.ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
   --- End of inner exception stack trace ---
   at Castle.DynamicProxy.ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
   at Castle.DynamicProxy.ProxyGenerator.CreateClassProxy(Type classToProxy, Type[] additionalInterfacesToProxy, ProxyGenerationOptions options, Object[] constructorArguments, IInterceptor[] interceptors)
   at Moq.CastleProxyFactory.CreateProxy(Type mockType, IInterceptor interceptor, Type[] interfaces, Object[] arguments) in /_/src/Moq/Interception/CastleProxyFactory.cs:line 62
   at Moq.Mock`1.InitializeInstance() in /_/src/Moq/Mock`1.cs:line 309
   at Moq.Mock`1.OnGetObject() in /_/src/Moq/Mock`1.cs:line 323
   at Moq.Mock.get_Object() in /_/src/Moq/Mock.cs:line 181
   at Moq.Mock`1.get_Object() in /_/src/Moq/Mock`1.cs:line 281
   at MarketplaceCommunicator.Test.ResultProccesors.ProcessFeedCampaignOfferTest_L0.<>c__DisplayClass16_0.<<Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn>b__1>d.MoveNext() in C:\Projects\Omega-API\Plasma2API\MarketplaceCommunicator.Test\ResultProccesors\ProcessFeedCampaignOfferTest_L0.cs:line 94
--- End of stack trace from previous location ---
   at FluentAssertions.Specialized.AsyncFunctionAssertions`2.NotThrowAsync(String because, Object[] becauseArgs).

  Stack Trace: 
LateBoundTestFramework.Throw(String message)
TestFrameworkProvider.Throw(String message)
DefaultAssertionStrategy.HandleFailure(String message)
AssertionScope.FailWith(Func`1 failReasonFunc)
AssertionScope.FailWith(Func`1 failReasonFunc)
AssertionScope.FailWith(String message, Object[] args)
DelegateAssertionsBase`2.NotThrowInternal(Exception exception, String because, Object[] becauseArgs)
AsyncFunctionAssertions`2.NotThrowAsync(String because, Object[] becauseArgs)
ProcessFeedCampaignOfferTest_L0.Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn() line 97
--- End of stack trace from previous location ---


Y esto es lo que tengo:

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
                _batchServiceBusSender)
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

        //[Theory]
        //[InlineData(true)]
        //[InlineData(false)]
        //public async Task Run_WhenNoErrors_ShouldSetPublishedStatus(bool update)
        //{
        //    // Arrange
        //    var campaign = new CampaignSQL
        //    {
        //        CampaignCountryId = 1,
        //        LaunchDate = DateTime.UtcNow,
        //        OmegaId = "OMEGA-1",
        //        CampaignGroup = new CampaignGroupSQL
        //        {
        //            SKU = "SKU123",
        //            Car = new CarSQL { CampaignParent = new CampaignParentSQL { SKU = "PARENT123" } }
        //        }
        //    };

        //    var campaignOffer = new CampaignOfferSQL
        //    {
        //        Campaign = campaign,
        //        Status = CampaignOfferStatusEnum.PublishingPendingToProcess.ToString()
        //    };

        //    var submissionResult = new SubmissionResult
        //    {
        //        SubmissionId = 12,
        //        CountryDelegationId = 5,
        //        Country = "ES",
        //        FeedSubmissionId = "FEED-99",
        //        Update = update
        //    };

        //    var campaignOffers = new List<CampaignOfferSQL> { campaignOffer };

        //    _campaignOfferRepository
        //        .Setup(x => x.GetBySubmissionId(submissionResult.SubmissionId, submissionResult.CountryDelegationId))
        //        .ReturnsAsync(campaignOffers);

        //    _processFeedCampaignOffer.CallBase = true;

        //    // Act
        //    await _processFeedCampaignOffer.Object.Run(submissionResult);

        //    // Assert
        //    campaignOffer.Status.Should().Be(CampaignOfferStatusEnum.Published.ToString());
        //    _plasmaLogger.Verify();
        //}

    }
}
