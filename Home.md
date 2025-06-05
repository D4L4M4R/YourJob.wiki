[Fact]
public async Task ProcessErrorCampaign_WhenServiceBusMessageIsTrue_ShouldSendCampaignBus()
{
    // Arrange
    var campaign = GetCampaign();
    var campaignGroupFeed = new CampaignGroupFeeds
    {
        CampaignGroupCountryDelegation = new List<CountryDelegationFeed>
        {
            new CountryDelegationFeed
            {
                CountryDelegationId = 1,
                MarketplaceIdEnc = "MKP",
                PublicationStatus = "Created"
            }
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

    _processResultCampaign
        .Setup(x => x.SendCampaignBus(It.IsAny<CampaignFeed>(), It.IsAny<string>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<int>>()))
        .ReturnsAsync(true)
        .Verifiable();

    var action = ActionEvolution.New("Feed");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error bus", true, action, 1, fromImages: false);

    // Assert
    _processResultCampaign.Verify(x =>
        x.SendCampaignBus(
            It.IsAny<CampaignFeed>(),
            "error bus",
            1,
            "PublishingError",
            "MKP",
            It.IsAny<List<int>>()),
        Times.Once);
}
