[Fact]
public void FillObjectsProcessResultFeed_WithErrorsAndWarnings_IncludesBothInErrorDetail()
{
    var campaignOffer = CampaignOfferFactory.New("PublishingPendingToProcess");
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
    FeedStatus feedStatus = FeedStatus.Processing;
    CampaignMessage busCampaign;
    int publishedOK;
    string errorDetail;
    CampaignOfferStatusEnum newStatus;

    var errors = new List<MarketplaceResultLine> { new MarketplaceResultLine { ErrorMessage = "Error fatal" } };
    var warnings = new List<MarketplaceResultLine> { new MarketplaceResultLine { ErrorMessage = "Warning leve" } };

    _processFeedCampaignOffer.Object.FillObjectsProcessResultFeed(
        submissionResult,
        out newStatus,
        ref feedStatus,
        out busCampaign,
        out publishedOK,
        out errorDetail,
        campaignErrors: errors,
        campaignWarnings: warnings,
        campaignOffer
    );

    errorDetail.Should().Contain("Error fatal");
    errorDetail.Should().Contain("Warning leve");
}
