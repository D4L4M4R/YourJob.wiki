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
