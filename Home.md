[Fact]
public async Task ValidateValidValues_ForEachMarketplace_ShouldCallGetTenantsAndValidateData()
{
    // Arrange
    var campaignCommand = GetCampaignCreateCommand(defaultMarketplaceId);
    campaignCommand.SecondaryMarketplaces= new List<string>() { "MK2", "MK3" };

    var calledTenants = new List<string>();
    var calledValidate = new List<string>();
    var errorDescription = new Dictionary<string, List<string>>();

    var service = new CampaignValidationServiceTestable(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        cache,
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
    Assert.Equal(3, calledTenants.Count);
    Assert.Equal(3, calledValidate.Count);
    Assert.Contains(defaultMarketplaceId, calledTenants);
    Assert.Contains("MK2", calledTenants);
    Assert.Contains("MK3", calledTenants);
}

[Fact]
public async Task ValidateValidValues_WhenValidateDataReturnsErrors_ShouldAddValidationErrors()
{
    // Arrange
    var campaignCommand = GetCampaignCreateCommand(defaultMarketplaceId);

    var errorDescription = new Dictionary<string, List<string>>();

    var service = new CampaignValidationServiceTestable(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        cache,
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
        errors.AddItem("Brand", $"{defaultMarketplaceId} - Invalid brand");
        errors.AddItem("Color", $"{defaultMarketplaceId} - Invalid color");
        return Task.CompletedTask;
    };

    // Act
    await service.ValidateValidValues(campaignCommand, "owner", "log123", "{}", errorDescription);

    // Assert
    Assert.Equal(2, errorDescription.Count);
    Assert.True(errorDescription.ContainsKey("Brand"));
    Assert.True(errorDescription.ContainsKey("Color"));
    Assert.Contains($"{defaultMarketplaceId} - Invalid brand", errorDescription["Brand"]);
    Assert.Contains($"{defaultMarketplaceId} - Invalid color", errorDescription["Color"]);
}