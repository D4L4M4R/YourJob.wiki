[Fact]
public void FillFromCampaignGroupMarketplaces_WithNullDelegation_ShouldReturnNull()
{
    // Arrange
    var campaign = new SimplyCampaignSQL
    {
        OmegaId = "OMEGA1",
        Id = 1,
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
        PlateNumber = "1234GNK",
        SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>()
    };

    // Act
    var result = _campaignMarketplacesService.FillFromCampaignGroupMarketplaces(campaign, null, "MKX");

    // Assert
    result.Should().BeNull();
}
