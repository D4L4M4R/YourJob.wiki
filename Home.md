[Fact]
public void FillFromCampaignGroupMarketplaces_WithValidInput_ShouldReturnMappedModel()
{
    // Arrange
    var campaign = new SimplyCampaignSQL
    {
        OmegaId = "OMEGA999",
        Id = 99,
        ValidationStatus = "Created",
        Draft = false,
        StockQuantity = 10,
        OwnerCountryCode = "ES",
        OwnerSubscription = "SUB1",
        CampaignGroupId = 1,
        CampaignParentId = 1,
        CampaignCountryId = "ES",
        CountryCountryCode = "ES",
        Sold = false,
        PlateNumber = "ZZZ1234",
        SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>()
    };

    var countryDelegation = new CountryDelegationSQL(
        new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"),
        new MarketplaceDelegationSQL { MarketplaceId = "MK-123" });

    var campaignGroupDelegation = new CampaignGroupCountryDelegationSQL(
        countryDelegation,
        null,
        "Published"
    );

    campaignGroupDelegation.SetExternalId("EXT-1");
    campaignGroupDelegation.SetCustomizationPath("custom/path");

    // Act
    var result = _campaignMarketplacesService.FillFromCampaignGroupMarketplaces(campaign, campaignGroupDelegation, "MK-123");

    // Assert
    result.Should().NotBeNull();
    result.CampaignId.Should().Be("OMEGA999");
    result.MarketplaceId.Should().Be("MK-123");
    result.Status.Should().Be("Published");
    result.ExternalId.Should().Be("EXT-1");
    result.CustomizationPath.Should().Be("custom/path");
}
