public class TestableCampaignValidationService : CampaignValidationService
{
    public TestableCampaignValidationService(
        IOwnerRepository ownerRepository,
        IPlasmaLogger plasmaLogger,
        ICountryDelegationRepository countryDelegationRepository,
        IMemoryCache memoryCache,
        IPartnerService partnerService,
        IMasterDataService masterDataService,
        IMediator mediator)
        : base(ownerRepository, plasmaLogger, countryDelegationRepository, memoryCache, partnerService, masterDataService, mediator)
    {
    }

    public async Task ValidateDataWrapper(
        CampaignCreateCommand command,
        string campaignIdLog,
        string receivedJson,
        Dictionary<string, List<string>> errorDescription,
        string originTenant,
        string destinationTenant,
        string marketplace,
        string owner)
    {
        await ValidateData(command, campaignIdLog, receivedJson, errorDescription, originTenant, destinationTenant, marketplace, owner);
    }
}
