[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenMainDelegationExists_ShouldReturnInCountryDelegations()
{
    // Arrange
    var countrySource = "ES";
    var marketplaceId = "MKT1";
    var owner = "owner";
    var delegation = new CountryDelegationSecurityData();

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, countrySource, true))
        .Returns(delegation);

    partnerService
        .Setup(x => x.GetPartnerTenant(marketplaceId))
        .ReturnsAsync("TenantMKT1");

    var memoryCache = new MemoryCache(new MemoryCacheOptions());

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
    Assert.Single(delegations);
    Assert.Empty(errors.PrimaryErrors);
    Assert.Empty(errors.SecondaryErrors);
}


[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenSecondaryDelegationNotFound_ShouldAddToSecondaryErrors()
{
    // Arrange
    var countrySource = "ES";
    var mainMarketplace = "MKT1";
    var secondaryMarketplace = "SEC1";
    var owner = "owner";

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(mainMarketplace, countrySource, true))
        .Returns(new CountryDelegationSecurityData());

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(secondaryMarketplace, countrySource, true))
        .Returns((CountryDelegationSecurityData)null);

    partnerService
        .Setup(x => x.GetPartnerTenant(It.IsAny<string>()))
        .ReturnsAsync("Tenant");

    var memoryCache = new MemoryCache(new MemoryCacheOptions());

    var service = new CampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    var (delegations, errors) = await service.ValidateMarketplaceIdsAsync(
        mainMarketplace,
        countrySource,
        owner,
        new List<string> { secondaryMarketplace },
        null,
        null);

    // Assert
    Assert.Single(errors.SecondaryErrors);
    Assert.Equal($"MarketplaceId '{secondaryMarketplace}' not valid for this country {countrySource}", errors.SecondaryErrors[0]);
}


[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenSecondaryDelegationFound_ShouldAddToCountryDelegations()
{
    // Arrange
    var countrySource = "ES";
    var mainMarketplace = "MKT1";
    var secondaryMarketplace = "SEC1";
    var owner = "owner";

    var delegation = new CountryDelegationSecurityData();

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(mainMarketplace, countrySource, true))
        .Returns(delegation);

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(secondaryMarketplace, countrySource, true))
        .Returns(delegation);

    partnerService
        .Setup(x => x.GetPartnerTenant(It.IsAny<string>()))
        .ReturnsAsync("Tenant");

    var memoryCache = new MemoryCache(new MemoryCacheOptions());

    var service = new CampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        memoryCache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object);

    // Act
    var (delegations, errors) = await service.ValidateMarketplaceIdsAsync(
        mainMarketplace,
        countrySource,
        owner,
        new List<string> { secondaryMarketplace },
        null,
        null);

    // Assert
    Assert.Equal(2, delegations.Count); // main + secondary
    Assert.Empty(errors.PrimaryErrors);
    Assert.Empty(errors.SecondaryErrors);
}


[Fact]
public async Task ValidateMarketplaceIdsAsync_WhenExceptionThrown_ShouldLogAndThrow()
{
    // Arrange
    var countrySource = "ES";
    var marketplaceId = "MKT1";
    var owner = "owner";
    var exception = new System.Exception("Database error");

    countryDelegationRepository
        .Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, countrySource, true))
        .Throws(exception);

    partnerService
        .Setup(x => x.GetPartnerTenant(marketplaceId))
        .ReturnsAsync("TenantMKT1");

    var memoryCache = new MemoryCache(new MemoryCacheOptions());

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
