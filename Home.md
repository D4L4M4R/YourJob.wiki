[Fact]
public async Task ProcessErrorCampaign_WhenBatchUpdate_ShouldCallSendBatchBus()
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

    var expectedBatchUpdate = new List<int> { 10, 20 };

    _campaignRepository
        .Setup(x => x.SaveCampaignProcessFeedErrorResult(
            It.IsAny<CampaignGroupFeeds>(),
            It.IsAny<CampaignFeed>(),
            out expectedBatchUpdate,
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

    var batches = new List<BatchSQL>
    {
        new BatchSQL { Id = 10 },
        new BatchSQL { Id = 20 }
    };

    _batchRepository
        .Setup(x => x.GetByListId(expectedBatchUpdate))
        .Returns(batches);

    _batchServiceBusSender
        .Setup(x => x.SendBatchBus(It.IsAny<BatchSQL>(), It.IsAny<int>()))
        .ReturnsAsync(true)
        .Verifiable();

    var action = ActionEvolution.New("Feed");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error", false, action, 1, fromImages: false);

    // Assert
    _batchServiceBusSender.Verify(x => x.SendBatchBus(It.IsAny<BatchSQL>(), It.IsAny<int>()), Times.Exactly(2));
}
