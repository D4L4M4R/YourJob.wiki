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

    public PartnerOrderModel CallParseOrder(PartnerOrderModel order, CampaignDocument campaign, string tenant, bool useMapping = true)
    {
        return base.ParseOrder(order, campaign, tenant, useMapping);
    }
}
