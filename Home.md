[Fact]
public async Task ValidateValidValues_Should_CallGetTenantsAndValidateData_ForEachMarketplace()
{
    // Arrange
    var campaignCommand = new CampaignCreateCommand
    {
        MarketplaceId = "MP1",
        CountrySource = "ES",
        SecondaryMarketplaces = new List<string> { "MP2", "MP3" }
    };

    var calledTenants = new List<string>();
    var calledValidate = new List<string>();
    var errorDescription = new Dictionary<string, List<string>>();

    var service = new CampaignValidationServiceTestable(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        new MemoryCache(new MemoryCacheOptions()),
        partnerService.Object,
        masterDataService.Object,
        mediator.Object
    );

    service.GetTenantsCallback = (owner, country, marketplace, campaignIdLog, receivedJson) =>
    {
        calledTenants.Add(marketplace);
        return Task.FromResult(("originTenant", "destinationTenant"));
    };

    service.ValidateDataCallback = (command, campaignIdLog, receivedJson, errorDesc, originTenant, destinationTenant, marketplace, owner) =>
    {
        calledValidate.Add(marketplace);
        return Task.CompletedTask;
    };

    // Act
    await service.ValidateValidValues(campaignCommand, "owner", "log123", "{}", errorDescription);

    // Assert
    Assert.Equal(3, calledTenants.Count);  // MP1, MP2, MP3
    Assert.Equal(3, calledValidate.Count);
    Assert.Contains("MP1", calledTenants);
    Assert.Contains("MP2", calledTenants);
    Assert.Contains("MP3", calledTenants);
}
