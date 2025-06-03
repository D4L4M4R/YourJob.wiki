using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using Castle.Core.Configuration;
using CosmosDBServices.CampaignServices;
using CosmosDBServices.FlatFileServices;
using Infrastructure;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator.Models;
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
        private readonly Mock<Microsoft.Extensions.Options.IOptions<ServiceSettings>> _serviceSettings;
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
            _serviceSettings = new Mock<Microsoft.Extensions.Options.IOptions<ServiceSettings>>(MockBehavior.Strict);

            _processFeedCampaign = new Mock<ProcessFeedCampaign>(
                _campaignRepository,
                _plasmaLogger,
                _countryDelegationRepository,
                _campaignCosmosDBServices,
                _campaignGroupRepository,
                _campaignParentRepository,
                _campaignOfferRepository,
                _flatFileCosmosDBServices,
                _serviceSettings,
                _mailsService,
                _configuration,
                _serviceBusMessageRepository,
                _batchRepository,
                _httpClientFactory,
                _serviceBusGeneric,
                _batchServiceBusSender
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


Por qué me da este error?

Message: 
  Did not expect any exception, but found System.ArgumentException: Can not instantiate proxy of class: MarketplaceCommunicator.ResultProcessors.ProcessFeedCampaign.
  Could not find a constructor that would match given arguments:
  Moq.Mock`1[RepositorySQLServer.Repositories.ICampaignRepository]
  Moq.Mock`1[Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger]
  <null>
  Moq.Mock`1[CosmosDBServices.CampaignServices.ICampaignCosmosDBServices]
  Moq.Mock`1[Ald.Omega.Dispatcher.Domain.ICampaignGroupRepository]
  <null>
  Moq.Mock`1[Ald.Omega.Dispatcher.Domain.ICampaignOfferRepository]
  Moq.Mock`1[CosmosDBServices.FlatFileServices.IFlatFileCosmosDBServices]
  Moq.Mock`1[Microsoft.Extensions.Options.IOptions`1[Infrastructure.ServiceSettings]]
  <null>
  <null>
  Moq.Mock`1[Ald.Omega.Dispatcher.Domain.IServiceBusMessageRepository]
  Moq.Mock`1[Ald.Omega.Dispatcher.Domain.IBatchRepository]
  <null>
  Moq.Mock`1[Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric]
  Moq.Mock`1[MarketplaceCommunicator.IBatchServiceBusSender]
   (Parameter 'constructorArguments')
   ---> System.MissingMethodException: Constructor on type 'Castle.Proxies.ProcessFeedCampaignProxy' not found.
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
     at MarketplaceCommunicator.Test.ResultProccesors.ProcessFeedCampaignTest_L0.<>c__DisplayClass18_0.<<Run_ShouldHandleCampaignGroupProcessing>b__0>d.MoveNext() in C:\Projects\Omega-API\Plasma2API\MarketplaceCommunicator.Test\ResultProccesors\ProcessFeedCampaignTest_L0.cs:line 90
  --- End of stack trace from previous location ---
     at FluentAssertions.Specialized.NonGenericAsyncFunctionAssertions.NotThrowAsync(String because, Object[] becauseArgs).

 Qué parámetros diferentes estoy pasando en el constructor?