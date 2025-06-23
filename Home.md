[Fact]
public async Task GetMarketplacesList_WithValidCampaign_ShouldReturnList()
{
    // Arrange
    var campaignGroupId = 999;
    var campaign = _fixture.Build<SimplyCampaignSQL>()
        .With(x => x.Id, 1)
        .With(x => x.CampaignGroupId, campaignGroupId)
        .Create();

    var delegationSQL = _fixture.Build<CampaignGroupCountryDelegationSQL>()
        .With(x => x.CountryDelegation, new CountryDelegationSQL
        {
            MarketplaceDelegation = new MarketplaceDelegationSQL { MarketplaceId = "MK123" }
        }).Create();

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
