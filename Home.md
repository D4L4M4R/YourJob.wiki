[Fact]
public void UpdateSoldWithError_ShouldCallRepositoryMethod()
{
    // Arrange
    var campaign = new SimplyCampaignSQL
    {
        Id = 123,
        OmegaId = "OMEGA1",
        ValidationStatus = "Created",
        Draft = false,
        StockQuantity = 5,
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

    var marketplaceId = "MK1";

    // Act
    _campaignMarketplacesService.UpdateSoldWithError(campaign, marketplaceId);

    // Assert
    _campaignGroupCountryDelegationRepository.Verify(
        r => r.UpdateSoldWithErrorWithRequest(campaign, marketplaceId),
        Times.Once);
}
