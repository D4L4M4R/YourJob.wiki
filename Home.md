[Fact]
public async Task ProcessErrorCampaign_WhenNotFromImages_ShouldSetPublicationErrorStatus()
{
    // Arrange
    var campaign = GetCampaign();
    var campaignGroupFeed = new CampaignGroupFeeds()
    {
        CampaignGroupCountryDelegation = new List<CountryDelegationFeed>()
        {
            new CountryDelegationFeed() { CountryDelegationId = 1, MarketplaceIdEnc = "MKP" }
        },
        Campaigns = new List<CampaignFeed>()
        {
            new CampaignFeed("1234", 1, "ES", "ES", "FILTER", "ES", "SKU", 1, "error", DateTime.UtcNow, DateTime.UtcNow.AddDays(3), "PSKU", "Created")
        }
    };

    _campaignRepository
        .Setup(x => x.SaveCampaignProcessFeedErrorResult(
            It.IsAny<CampaignGroupFeeds>(),
            It.IsAny<CampaignFeed>(),
            out It.Ref<List<int>>.IsAny,
            out It.Ref<List<int>>.IsAny,
            It.IsAny<int>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<ActionEvolution>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<int?>()
        ));

    _campaignCosmosServices
        .Setup(x => x.UpdateCampaign(campaign, "1"))
        .ReturnsAsync(new Campaign());

    var action = ActionEvolution.New("Feed");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "some error", false, action, 1, fromImages: false);

    // Assert
    _campaignCosmosServices.Verify(x => x.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>()), Times.Once);
    _plasmaLogger.Verify(x => x.WriteLog(
        campaign.Id,
        LogCodes.ProcessFeedCampaign,
        It.IsAny<string>(),
        It.Is<string>(s => s.Contains("some error"))
    ), Times.Once);
}
