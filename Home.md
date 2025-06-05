[Fact]
public void FillObjectsProcessResultFeed_NoErrors_SetsPublishedStatusAndBusCampaign()
{
    // Arrange
    var campaignOffer = CampaignOfferFactory.New("PublishingPendingToProcess");
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
    FeedStatus feedStatus = FeedStatus.Processing;
    CampaignMessage busCampaign;
    int publishedOK;
    string errorDetail;
    CampaignOfferStatusEnum newStatus;

    // Act
    _processFeedCampaignOffer.Object.FillObjectsProcessResultFeed(
        submissionResult,
        out newStatus,
        ref feedStatus,
        out busCampaign,
        out publishedOK,
        out errorDetail,
        campaignErrors: new List<MarketplaceResultLine>(),
        campaignWarnings: new List<MarketplaceResultLine>(),
        campaignOffer
    );

    // Assert
    newStatus.Should().Be(CampaignOfferStatusEnum.Published);
    feedStatus.Should().Be(FeedStatus.ProcessedOK);
    publishedOK.Should().Be(1);
    errorDetail.Should().BeEmpty();
    campaignOffer.Status.Should().Be(CampaignOfferStatusEnum.Published.ToString());
    busCampaign.Should().NotBeNull();
}
