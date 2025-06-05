[Fact]
public void FillObjectsProcessResultFeed_WithErrors_SetsPublishingErrorStatus()
{
    var campaignOffer = CampaignOfferFactory.New("PublishingPendingToProcess");
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
    FeedStatus feedStatus = FeedStatus.Processing;
    CampaignMessage busCampaign;
    int publishedOK;
    string errorDetail;
    CampaignOfferStatusEnum newStatus;

    var errors = new List<MarketplaceResultLine> { new MarketplaceResultLine { ErrorMessage = "Error fatal" } };

    _processFeedCampaignOffer.Object.FillObjectsProcessResultFeed(
        submissionResult,
        out newStatus,
        ref feedStatus,
        out busCampaign,
        out publishedOK,
        out errorDetail,
        campaignErrors: errors,
        campaignWarnings: new List<MarketplaceResultLine>(),
        campaignOffer
    );

    newStatus.Should().Be(CampaignOfferStatusEnum.PublishingError);
    feedStatus.Should().Be(FeedStatus.ProcessedKO);
    publishedOK.Should().Be(0);
    errorDetail.Should().Contain("Error fatal");
    busCampaign.Should().NotBeNull();
}
