[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenMainDelegationNotFound_ShouldLogErrorAndAddToPrimaryError()
{
    // Arrange
    var countrySource = "ES";
    var marketplaceId = "MKT1";
    var owner = "owner";
    var tenant = "TenantMKT1";

    // Devolvemos null en GetCountryDelegationByMarketplaceId
    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, countrySource, true))
        .Returns((CountryDelegationSecurityData)null);

    // Simulamos tenant desde partnerService
    partnerService
        .Setup(x => x.GetPartnerTenant(marketplaceId))
        .ReturnsAsync(tenant);

    // Creamos una instancia real de MemoryCache
    var memoryCache = new MemoryCache(new MemoryCacheOptions());

    // Creamos el servicio con cache real
    var service = new CampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    var (delegations, errors) = await service.ValidateMarketplaceIdsAsync(marketplaceId, countrySource, owner, null, null, null);

    // Assert
    Assert.NotNull(errors);
    Assert.Single(errors.PrimaryErrors);
    Assert.Equal($"MarketplaceId '{marketplaceId}' not valid for this country {countrySource}", errors.PrimaryErrors[0]);
}
