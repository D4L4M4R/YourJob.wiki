[Fact]
public async Task ValidateValidValues_ShouldNotAddErrors_WhenValidationIsCorrect()
{
    // Arrange
    var campaignCommand = new CampaignCreateCommand
    {
        MarketplaceId = "MKT1",
        CountrySource = "ES"
    };
    var errorDescription = new Dictionary<string, List<string>>();

    // Mock GetTenants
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
        .Setup<Task>("GetTenants", ItExpr.IsAny<string>(), ItExpr.IsAny<string>(), ItExpr.IsAny<string>(), ItExpr.IsAny<string>(), ItExpr.IsAny<string>())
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
        .Returns(Task.CompletedTask);

    // Act
    await serviceMock.Object.ValidateValidValues(campaignCommand, "owner", "CID", "{}", errorDescription);

    // Assert
    Assert.Empty(errorDescription);
}
