[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenMainDelegationExists_ShouldReturnInCountryDelegations()
{
    // Arrange
    var memoryCache = new MemoryCache(new MemoryCacheOptions());
    var countryDelegation = new CountryDelegationSecurityData();

    partnerService.Setup(x => x.GetPartnerTenant("MKT1")).ReturnsAsync("TenantMKT1");

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId("MKT1", "owner", true)) // countrySourcemod = owner
        .Returns(countryDelegation);

    var service = new CampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    var (delegations, errors) = await service.ValidateMarketplaceIdsAsync("MKT1", "ES", "owner", null, null, null);

    // Assert
    Assert.Single(delegations);
    Assert.Same(countryDelegation, delegations[0]);
    Assert.Empty(errors.PrimaryErrors);
}
