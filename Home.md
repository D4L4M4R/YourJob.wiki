[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenSecondaryDelegationFound_ShouldAddToCountryDelegations()
{
    // Arrange
    var memoryCache = new MemoryCache(new MemoryCacheOptions());
    var mainDelegation = new CountryDelegationSecurityData();
    var secondaryDelegation = new CountryDelegationSecurityData();

    partnerService.Setup(x => x.GetPartnerTenant("MKT1")).ReturnsAsync("TenantMKT1");

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId("MKT1", "owner", true))
        .Returns(mainDelegation);
    
    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId("MKT2", "owner", true))
        .Returns(secondaryDelegation);

    var secondaryMarketplaces = new List<string> { "MKT2" };

    var service = new CampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    var (delegations, errors) = await service.ValidateMarketplaceIdsAsync("MKT1", "ES", "owner", secondaryMarketplaces, null, null);

    // Assert
    Assert.Equal(2, delegations.Count);
    Assert.Empty(errors.PrimaryErrors);
    Assert.Empty(errors.SecondaryErrors);
}
