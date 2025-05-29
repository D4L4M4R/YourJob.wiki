        public class CampaignValidationServiceTestable : CampaignValidationService
        {
            public CampaignValidationServiceTestable(
                IOwnerRepository ownerRepo,
                IPlasmaLogger logger,
                ICountryDelegationRepository countryRepo,
                IMemoryCache cache,
                IPartnerService partnerService,
                IMasterDataService masterData,
                IMediator mediator)
                : base(ownerRepo, logger, countryRepo, cache, partnerService, masterData, mediator)
            {
            }

            public Func<string, string, string, string, string, Task<(string, string)>> GetTenantsCallback { get; set; }
            public Func<CampaignCreateCommand, string, string, Dictionary<string, List<string>>, string, string, string, string, Task> ValidateDataCallback { get; set; }

            protected internal override Task<(string, string)> GetTenants(string owner, string countrySource, string marketplace, string campaignIdLog, string receivedJson)
                => GetTenantsCallback(owner, countrySource, marketplace, campaignIdLog, receivedJson);

            protected internal override Task ValidateData(CampaignCreateCommand cmd, string campaignIdLog, string receivedJson, Dictionary<string, List<string>> errors, string origin, string dest, string marketplace, string owner)
                => ValidateDataCallback(cmd, campaignIdLog, receivedJson, errors, origin, dest, marketplace, owner);
        }