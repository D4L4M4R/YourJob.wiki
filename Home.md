[Fact]
public async Task ProcessErrorCampaign_WhenActionIsErrorUpdateImages_ShouldLogImageError()
{
    // Arrange
    var campaign = GetCampaign();
    var campaignGroupFeed = new CampaignGroupFeeds()
    {
        CampaignGroupCountryDelegation = new List<CountryDelegationFeed>
        {
            new CountryDelegationFeed { CountryDelegationId = 1, MarketplaceIdEnc = "MKP" }
        },
        Campaigns = new List<CampaignFeed>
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
        .Setup(x => x.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>()))
        .ReturnsAsync(new Campaign());

    var action = ActionEvolution.New("ErrorUpdateImages");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error images", false, action, 1, fromImages: true);

    // Assert
    _plasmaLogger.Verify(x =>
        x.WriteLog("1", LogCodes.ProcessImageKo, "", "error images", It.IsAny<string>()),
        Times.Once);
}
