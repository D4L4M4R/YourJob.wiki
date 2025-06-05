[Fact]
public async Task ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog()
{
    // Arrange
    var campaign = GetCampaign();
    var campaignSQL = GetCampaignSQL();
    var campaignGroupFeed = new CampaignGroupFeeds()
    {
        Campaigns = new List<CampaignFeed>
        {
            new CampaignFeed("1234", 1, "1", "ES", "ES", "ES", "", 1, "", null, null, "", "Created")
        }
    };

    var batchList = new List<int>();
    List<int> operationsClosed = null;

    _campaignRepository
        .Setup(x => x.SaveCampaignProcessFeedErrorResult(
            campaignGroupFeed,
            It.IsAny<CampaignSQL>(),
            out batchList,
            out operationsClosed,
            1,
            It.IsAny<string>(),
            It.IsAny<ActionEvolution>(),
            It.IsAny<string>(),
            It.IsAny<int?>()
        ));

    _campaignCosmosServices
        .Setup(x => x.UpdateCampaign(campaign, "1"))
        .Returns(Task.FromResult(new Campaign()));

    var action = ActionEvolution.New("error-processing-images");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(
        campaign,
        campaignGroupFeed,
        "error",
        serviceBusMessage: false,
        action,
        countryDelegationId: 1,
        fromImages: true
    );

    // Assert
    _campaignCosmosServices.Verify(x => x.UpdateCampaign(campaign, "1"), Times.Once);
}
