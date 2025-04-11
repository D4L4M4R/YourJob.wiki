El problema es que el service tiene esto:

    public class CampaignService : ICampaignService
    {
        private readonly RepositorySQLServer.Repositories.ICampaignRepository _campaignRepository;
        private readonly ICampaignParentRepository _campaignParentRepository;
        private readonly IEntityEvolutionRepository _entityEvolutionRepository;
        private readonly IOrderRepository _orderRepository;
        private readonly IBatchRepository _batchRepository;
        private readonly IBatchCampaignRepository _batchCampaignRepository;
        private readonly IMapper _mapper;
        private readonly ICampaignGroupRepository _campaignGroupRepository;
        private readonly IPlasmaLogger _plasmaLogger;
        private readonly ICampaignOfferRepository _campaignOfferRepository;
        private readonly ICampaignGroupCountryDelegationRepository _campaignGroupCountryDelegationRepository;
        private readonly ICampaignGroupQueries _campaignGroupQueries;

        /// <summary>
        /// Campaign cosmos service
        /// </summary>
        protected readonly ICampaignCosmosDBServices _campaignCosmoServices;

        private readonly IValidator<CarSearchersQueryCommand> _carSearchersQueryValidator;

        private readonly IValidator<CampaignsErroredQueryCommand> _campaignsErroredQueryValidator;

        public CampaignService(RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, ICampaignParentRepository campaignParentRepository,
                        IMapper mapper, IEntityEvolutionRepository entityEvolutionRepository, IOrderRepository orderRepository,
                        IBatchRepository batchRepository, IBatchCampaignRepository batchCampaignRepository,
                        ICampaignGroupRepository campaignGroupRepository, IPlasmaLogger plasmaLogger, ICampaignOfferRepository campaignOfferRepository,
                        ICampaignGroupCountryDelegationRepository campaignGroupCountryDelegationRepository, ICampaignGroupQueries campaignGroupQueries,
                        IValidator<CarSearchersQueryCommand> carSearchersQueryValidator)
        {
            _campaignRepository = campaignRepository;
            _campaignParentRepository = campaignParentRepository;
            _mapper = mapper;
            _entityEvolutionRepository = entityEvolutionRepository;
            _orderRepository = orderRepository;
            _batchRepository = batchRepository;
            _batchCampaignRepository = batchCampaignRepository;
            _campaignGroupRepository = campaignGroupRepository;
            _plasmaLogger = plasmaLogger;
            _campaignOfferRepository = campaignOfferRepository;
            _campaignGroupCountryDelegationRepository = campaignGroupCountryDelegationRepository;
            _campaignGroupQueries = campaignGroupQueries;
            _carSearchersQueryValidator = carSearchersQueryValidator;
        }