[Fact]
public async Task GetMarketplacesList_WithValidCampaign_ShouldReturnList()
{
    // Arrange
    var campaignGroupId = 999;
    var campaign = new SimplyCampaignSQL
    {
        Id = 1,
        CampaignGroupId = campaignGroupId
    };

    var countryDelegation = new CountryDelegationSQL(
        new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"),
        new MarketplaceDelegationSQL { MarketplaceId = "MK123" }
    )
    {
        Id = 10
    };

    var campaignGroupDelegation = new CampaignGroupCountryDelegationSQL
    {
        PublicationStatus = "Published",
        PublicationDate = DateTime.UtcNow,
        CancelPublicationDate = null,
        ExternalId = "EXT1",
        PublicationErrorDetail = null,
        CustomizationPath = null,
        CorrectSendCustomizationFile = true,
        SoldWithError = false
    };

    // Usamos el constructor alternativo si existe
    campaignGroupDelegation.SetCountryDelegation(countryDelegation); // Esto asume que tienes un método público para setearlo

    _campaignGroupCountryDelegationRepository
        .Setup(r => r.GetListByCampaignGroupIdAsync(campaignGroupId))
        .ReturnsAsync(new List<CampaignGroupCountryDelegationSQL> { campaignGroupDelegation });

    // Act
    var result = await _campaignMarketplacesService.GetMarketplacesList(campaign);

    // Assert
    result.Should().NotBeNull();
    result.Should().HaveCount(1);
    result[0].MarketplaceId.Should().Be("MK123");
}
