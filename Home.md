[Fact]
public async Task ValidateMarketplaceIdsAsync_ShouldLogErrorAndAddToPrimaryError_WhenMainDelegationNotFound()
{
    // Arrange
    object dummy = null!;
    cache.Setup(x => x.TryGetValue(It.IsAny<object>(), out dummy)).Returns(false);

    partnerService.Setup(x => x.GetPartnerTenant("MKT1")).ReturnsAsync("TenantMKT1");
    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId("MKT1", "ES", true))
        .Returns((CountryDelegationSecurityData)null);

    // Act
    var (delegations, errors) = await _service.ValidateMarketplaceIdsAsync("MKT1", "ES", "owner", null, null, null);

    // Assert
    Assert.Single(errors.PrimaryErrors);
    Assert.Equal("MarketplaceId 'MKT1' not valid for this country ES", errors.PrimaryErrors[0]);
}
