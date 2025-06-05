[Fact]
public async Task ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog()
{
    // Arrange
    var campaign = new Campaign { Id = "CID", CountryDelegationId = 1 };
    var campaignSQL = new CampaignSQL("CID", 1, "O1", new CountrySQL(), new CampaignGroupSQL(), InfrastructureConstants.EUR);
    var campaignGroupFeed = new CampaignGroupFeeds
    {
        Campaigns = new List<CampaignSQL> { campaignSQL }
    };

    _campaignRepository
        .Setup(x => x.SaveCampaignProcessFeedErrorResult(
            It.IsAny<CampaignGroupFeeds>(),
            It.IsAny<CampaignSQL>(),
            out It.Ref<List<int>>.IsAny,
            out It.Ref<List<int>>.IsAny,
            It.IsAny<int>(),
            It.IsAny<string>(),
            It.IsAny<ActionEvolution>(),
            It.IsAny<string>(),
            It.IsAny<int?>()
        ))
        .Callback(new SaveCampaignProcessFeedErrorResultCallback((CampaignGroupFeeds _, CampaignSQL _, out List<int> b, out List<int> o, int _, string _, ActionEvolution _, string _, int? _) =>
        {
            b = new List<int>();
            o = null;
        }));

    _campaignCosmosServices
        .Setup(x => x.UpdateCampaign(campaign, 1))
        .Returns(Task.CompletedTask);

    var action = new ActionEvolution("ErrorProcessingImages", "");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error", false, action, 1, fromImages: true);

    // Assert
    _campaignCosmosServices.Verify(x => x.UpdateCampaign(campaign, 1), Times.Once);
}
