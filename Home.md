processFeedCampaignOffer
    .Protected()
    .Setup("FillObjectsProcessResultFeed",
        ItExpr.IsAny<SubmissionResult>(),
        out status,
        ref It.Ref<FeedStatus>.IsAny,
        out busMessage,
        out count,
        out error,
        ItExpr.IsAny<List<MarketplaceResultLine>>(),
        ItExpr.IsAny<List<MarketplaceResultLine>>(),
        ItExpr.IsAny<CampaignOfferSQL>())
    .Callback((SubmissionResult _, out CampaignOfferStatusEnum outStatus, ref FeedStatus refFeedStatus,
               out CampaignMessage outBusMessage, out int outCount, out string outError,
               List<MarketplaceResultLine> _, List<MarketplaceResultLine> _, CampaignOfferSQL _) =>
    {
        outStatus = CampaignOfferStatusEnum.Published;
        refFeedStatus = FeedStatus.ProcessedKO; // Esto fuerza el bloque que queremos
        outBusMessage = new CampaignMessage();
        outCount = 0;
        outError = "";
    });
