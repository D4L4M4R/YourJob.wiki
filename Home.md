[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenExceptionThrown_ShouldLogAndThrow()
{
    // Arrange
    var countrySource = "ES";
    var marketplaceId = "MKT1";
    var owner = "owner";

    var exception = new Exception("Database error");

    var memoryCache = new MemoryCache(new MemoryCacheOptions());

    partnerService
        .Setup(x => x.GetPartnerTenant(marketplaceId))
        .ReturnsAsync("TenantMKT1");

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)) // ← countrySourcemod = owner
        .Throws(exception);

    var service = new CampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    var act = async () => await service.ValidateMarketplaceIdsAsync(marketplaceId, countrySource, owner, null, null, null);

    // Assert
    var thrown = await Assert.ThrowsAsync<Exception>(act);
    Assert.Equal("Database error", thrown.Message);

    plasmaLogger.Verify(x =>
        x.WriteLog(It.IsAny<string>(),
                   It.IsAny<string>(),
                   It.IsAny<string>(),
                   It.IsAny<string>(),
                   It.Is<string>(s => s.Contains("Database error"))),
        Times.Once);
}
