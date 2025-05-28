[Fact]
public async Task ValidateValidValues_Should_AddValidationErrors_WhenValidateDataReturnsErrors()
{
    // Arrange
    var campaignCommand = new CampaignCreateCommand
    {
        MarketplaceId = "MP1",
        CountrySource = "ES"
    };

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

    service.GetTenantsCallback = (_, _, _, _, _) =>
    {
        return Task.FromResult(("originTenant", "destinationTenant"));
    };

    service.ValidateDataCallback = (command, campaignIdLog, receivedJson, errors, originTenant, destinationTenant, marketplace, owner) =>
    {
        errors.AddItem("Brand", "MP1 - Invalid brand");
        errors.AddItem("Color", "MP1 - Invalid color");
        return Task.CompletedTask;
    };

    // Act
    await service.ValidateValidValues(campaignCommand, "owner", "log123", "{}", errorDescription);

    // Assert
    Assert.Equal(2, errorDescription.Count);
    Assert.True(errorDescription.ContainsKey("Brand"));
    Assert.True(errorDescription.ContainsKey("Color"));
    Assert.Contains("MP1 - Invalid brand", errorDescription["Brand"]);
    Assert.Contains("MP1 - Invalid color", errorDescription["Color"]);
}
