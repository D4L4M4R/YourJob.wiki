[Fact]
public async Task GetMarketplacesList_WithValidCampaign_ShouldReturnList()
{
    // Arrange
    var campaignGroupId = 999;
    var campaign = new SimplyCampaignSQL
    {
        Id = 1,
        OmegaId = "OMEGA1",
        ValidationStatus = "Created",
        Draft = false,
        StockQuantity = 10,
        OwnerCountryCode = "ES",
        OwnerSubscription = "SUB1",
        CampaignGroupId = campaignGroupId,
        CampaignParentId = 1,
        CampaignCountryId = "ES",
        CountryCountryCode = "ES",
        Sold = false,
        PlateNumber = "1234GNK",
        SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>()
    };

    var countryDelegation = new CountryDelegationSQL(
        new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"),
        new MarketplaceDelegationSQL { MarketplaceId = "MK123" }
    );

    var delegationSQL = new CampaignGroupCountryDelegationSQL(
        countryDelegation,
        null, // no hace falta el CampaignGroup en este test
        "Published"
    );

    _campaignGroupCountryDelegationRepository
        .Setup(r => r.GetListByCampaignGroupIdAsync(campaignGroupId))
        .ReturnsAsync(new List<CampaignGroupCountryDelegationSQL> { delegationSQL });

    // Act
    var result = await _campaignMarketplacesService.GetMarketplacesList(campaign);

    // Assert
    result.Should().NotBeNull();
    result.Should().HaveCount(1);
    result[0].MarketplaceId.Should().Be("MK123");
}
