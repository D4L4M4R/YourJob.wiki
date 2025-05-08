Pero si es la clase que habíamos creado nosotros y que está dentro de la clase de test!

        public class TestableOrderServiceBase : OrderServiceBase
        {
            public TestableOrderServiceBase(
                IOptions<ServiceSettings> serviceSettings,
                IOptions<PartnerSettings> partnerSettings,
                IPlasmaLogger logService,
                IMapper mapper,
                IOrdersCosmosRepository ordersRepository,
                ICampaignCosmosRepository campaignCosmosRepository,
                IOmegaServiceCommunicator omegaServiceCommunicator,
                IPartnerService partnerService,
                IMasterDataService masterDataService)
                : base(serviceSettings, partnerSettings, logService, mapper, ordersRepository, campaignCosmosRepository, omegaServiceCommunicator, partnerService, masterDataService)
            {
            }

            public PartnerOrderModel CallParseOrder(PartnerOrderModel orderOmegaModel, CampaignDocument campaign, string partnerDictionaryTenant, bool useMapping = true)
            {
                return base.ParseOrder(orderOmegaModel, campaign, partnerDictionaryTenant, useMapping);
            }
        }

Ya la he puesto pública pero me da este error:

Message: 
System.ArgumentException : Can not instantiate proxy of class: OmegaPartnerAPI.IntegrationsTests.Services.OrderServiceBaseTests_L0+TestableOrderServiceBase.
Could not find a constructor that would match given arguments:
Castle.Proxies.IOptions`1Proxy
Microsoft.Extensions.Options.OptionsWrapper`1[Infrastructure.PartnerSettings]
Castle.Proxies.IPlasmaLoggerProxy
Castle.Proxies.IMapperProxy
Castle.Proxies.IOrdersCosmosRepositoryProxy
Castle.Proxies.ICampaignCosmosRepositoryProxy
Castle.Proxies.IOmegaServiceCommunicatorProxy
Castle.Proxies.IMasterDataServiceProxy
Castle.Proxies.IPartnerServiceProxy
 (Parameter 'constructorArguments')
---- System.MissingMethodException : Constructor on type 'Castle.Proxies.TestableOrderServiceBaseProxy' not found.

