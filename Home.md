Este test:

        [Fact]
        public async Task Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn()
        {
            // Arrange
            SubmissionResult submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

            _campaignOfferRepository.Setup(x => x.GetBySubmissionId(12, 5)).ReturnsAsync(new List<CampaignOfferSQL>());

            _processFeedCampaignOffer.CallBase = true;

            // Act
            await _processFeedCampaignOffer.Object.Run(submissionResult);

            // Assert
            _plasmaLogger.Verify();
        }

Me está dando este error:

Message: 
System.ArgumentException : Can not instantiate proxy of class: MarketplaceCommunicator.ResultProcessors.ProcessFeedCampaignOffer.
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
---- System.MissingMethodException : Constructor on type 'Castle.Proxies.ProcessFeedCampaignOfferProxy' not found.

  Stack Trace: 
ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
ProxyGenerator.CreateClassProxy(Type classToProxy, Type[] additionalInterfacesToProxy, ProxyGenerationOptions options, Object[] constructorArguments, IInterceptor[] interceptors)
CastleProxyFactory.CreateProxy(Type mockType, IInterceptor interceptor, Type[] interfaces, Object[] arguments) line 62
Mock`1.InitializeInstance() line 309
Mock`1.OnGetObject() line 323
Mock.get_Object() line 181
Mock`1.get_Object() line 281
ProcessFeedCampaignOfferTest_L0.Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn() line 91
--- End of stack trace from previous location ---
----- Inner Stack Trace -----
RuntimeType.CreateInstanceImpl(BindingFlags bindingAttr, Binder binder, Object[] args, CultureInfo culture)
ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
