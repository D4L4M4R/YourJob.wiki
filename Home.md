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

    // Método público para testear el método protegido ValidateData
    public Task ValidateDataPublic(
        CampaignCreateCommand cmd,
        string campaignIdLog,
        string receivedJson,
        Dictionary<string, List<string>> errors,
        string origin,
        string dest,
        string marketplace,
        string owner)
    {
        return base.ValidateData(cmd, campaignIdLog, receivedJson, errors, origin, dest, marketplace, owner);
    }

    // Método público para testear GetTenants si lo necesitas también
    public Task<(string origin, string destination)> GetTenantsPublic(
        string owner,
        string countrySource,
        string marketplace,
        string campaignIdLog,
        string receivedJson)
    {
        return base.GetTenants(owner, countrySource, marketplace, campaignIdLog, receivedJson);
    }
}
