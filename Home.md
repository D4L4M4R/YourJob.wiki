[Fact]
public async Task ValidateValidValues_WithMultipleMarketplaces_ShouldAddErrorsIfReturned()
{
    // Arrange
    var campaignCommand = new CampaignCreateCommand
    {
        MarketplaceId = "MKT1",
        CountrySource = "ES",
        SecondaryMarketplaces = new List<string> { "MKT2", "MKT3" }
    };
    var errorDescription = new Dictionary<string, List<string>>();

    var serviceMock = new Mock<CampaignValidationService>(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object
    ) { CallBase = true };

    serviceMock
        .Protected()
        .Setup<Task<(string, string)>>("GetTenants", ItExpr.IsAny<string>(), ItExpr.IsAny<string>(), ItExpr.IsAny<string>(), ItExpr.IsAny<string>(), ItExpr.IsAny<string>())
        .ReturnsAsync(("TenantOrigin", "TenantDest"));

    serviceMock
        .Protected()
        .Setup<Task>("ValidateData",
            ItExpr.IsAny<CampaignCreateCommand>(),
            ItExpr.IsAny<string>(),
            ItExpr.IsAny<string>(),
            ItExpr.IsAny<Dictionary<string, List<string>>>(),
            ItExpr.IsAny<string>(),
            ItExpr.IsAny<string>(),
            ItExpr.IsAny<string>(),
            ItExpr.IsAny<string>())
        .Callback<CampaignCreateCommand, string, string, Dictionary<string, List<string>>, string, string, string, string>((_, _, _, errors, _, _, marketplace, _) =>
        {
            errors.AddItem("Field", $"{marketplace} - error message");
        })
        .Returns(Task.CompletedTask);

    // Act
    await serviceMock.Object.ValidateValidValues(campaignCommand, "owner", "CID", "{}", errorDescription);

    // Assert
    Assert.Equal(3, errorDescription["Field"].Count);
    Assert.Contains("MKT1 - error message", errorDescription["Field"]);
    Assert.Contains("MKT2 - error message", errorDescription["Field"]);
    Assert.Contains("MKT3 - error message", errorDescription["Field"]);
}
