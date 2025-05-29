[Fact]
public async Task ValidateMetadataValidValues_WhenValid_ShouldCompleteWithoutErrors()
{
    // Arrange
    var command = new CampaignCreateCommand
    {
        MarketplaceId = "MKT1",
        Metadata = new MetadataCommand() // Asume que no requiere validación forzada
    };

    var errors = new Dictionary<string, List<string>>();

    var service = new CampaignValidationServiceTestable(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        cache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object
    );

    // Act
    await service.ValidateMetadataValidValues(command, "OWNER1", "LOGID123", "JSON_CONTENT", errors);

    // Assert
    Assert.Empty(errors); // No se espera error
}


[Fact]
public async Task ValidateMetadataValidValues_WhenExceptionThrown_ShouldLogError()
{
    // Arrange
    var command = new CampaignCreateCommand
    {
        MarketplaceId = "MKT1",
        Metadata = new MetadataCommand()
    };

    var errors = new Dictionary<string, List<string>>();

    var service = new CampaignValidationServiceWithMetadataException(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        cache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object
    );

    // Act
    await service.ValidateMetadataValidValues(command, "OWNER1", "LOGID123", "JSON_CONTENT", errors);

    // Assert
    Assert.Single(errors); // Se espera al menos una entrada por el catch
    Assert.True(errors.ContainsKey("MarketplaceValidation"));
    Assert.Contains("Error while validating metadata values for marketplace MKT1", errors["MarketplaceValidation"][0]);
}



public class CampaignValidationServiceWithMetadataException : CampaignValidationServiceTestable
{
    public CampaignValidationServiceWithMetadataException(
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

    protected internal override Task ValidateMetadataValues(
        CampaignCreateCommand cmd,
        string campaignIdLog,
        string receivedJson,
        Dictionary<string, List<string>> errors,
        string marketplace,
        string owner)
    {
        throw new Exception("Simulated metadata validation failure");
    }
}
