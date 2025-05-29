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

    // Métodos virtuales que puedes sobreescribir si quieres controlar el comportamiento
    protected internal override Task<(string, string)> GetTenants(
        string owner, string countrySource, string marketplace, string campaignIdLog, string receivedJson)
        => base.GetTenants(owner, countrySource, marketplace, campaignIdLog, receivedJson);

    protected internal override Task ValidateData(
        CampaignCreateCommand cmd,
        string campaignIdLog,
        string receivedJson,
        Dictionary<string, List<string>> errors,
        string origin,
        string dest,
        string marketplace,
        string owner)
        => base.ValidateData(cmd, campaignIdLog, receivedJson, errors, origin, dest, marketplace, owner);
}


public class CampaignValidationServiceWithErrors : CampaignValidationServiceTestable
{
    public CampaignValidationServiceWithErrors(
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

    protected internal override Task ValidateData(
        CampaignCreateCommand cmd,
        string campaignIdLog,
        string receivedJson,
        Dictionary<string, List<string>> errors,
        string origin,
        string dest,
        string marketplace,
        string owner)
    {
        errors.AddItem("Brand", $"{marketplace} - Invalid brand");
        errors.AddItem("Color", $"{marketplace} - Invalid color");
        return Task.CompletedTask;
    }
}


public class CampaignValidationServiceWithTenantException : CampaignValidationServiceTestable
{
    public CampaignValidationServiceWithTenantException(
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

    protected internal override Task<(string, string)> GetTenants(
        string owner, string countrySource, string marketplace, string campaignIdLog, string receivedJson)
        => throw new Exception("Error from GetTenants");
}






[Fact]
public async Task ValidateValidValues_WhenValidateDataReturnsErrors_ShouldAddValidationErrors()
{
    // Arrange
    var campaignCommand = GetCampaignCreateCommand(defaultMarketplaceId);
    var errorDescription = new Dictionary<string, List<string>>();

    var service = new CampaignValidationServiceTestableWithErrors(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        cache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    await service.ValidateValidValues(campaignCommand, "owner", "log123", "{}", errorDescription);

    // Assert
    Assert.Equal(2, errorDescription.Count);
    Assert.Contains("Brand", errorDescription.Keys);
    Assert.Contains("Color", errorDescription.Keys);
    Assert.Contains($"{defaultMarketplaceId} - Invalid brand", errorDescription["Brand"]);
    Assert.Contains($"{defaultMarketplaceId} - Invalid color", errorDescription["Color"]);
}
