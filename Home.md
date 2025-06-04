[Fact]
public void FillObjectsProcessResultFeed_WhenErrorsExist_ShouldSetPublishingErrorStatus()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
    submissionResult.Update = false; // prueba también con true en otro test

    var campaignSubmission = GetCampaignsSubmission();
    var campaignGroupSubmission = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();

    campaignGroupSubmission.CampaignGroupCountryDelegation = new List<CampaignGroupFeeds.CountryDelegationFeed>
    {
        new() { CountryDelegationId = submissionResult.CountryDelegationId }
    };

    var errors = new List<MarketplaceResultLine>
    {
        new MarketplaceResultLine { ErrorMessage = "Error 1" },
        new MarketplaceResultLine { ErrorMessage = "Error 2" }
    };

    var warnings = new List<MarketplaceResultLine>();

    var feedStatus = FeedStatus.ProcessedOK; // initial value
    CampaignMarketplaceStatus status;
    CampaignMessage busMessage;
    string errorDetail;
    int publishedOK = 0;

    _processFeedCampaign.CallBase = true;

    // Act
    _processFeedCampaign.Object.FillObjectsProcessResultFeed(
        submissionResult,
        out status,
        ref feedStatus,
        out busMessage,
        out publishedOK,
        out errorDetail,
        errors,
        warnings,
        campaignSubmission,
        campaignGroupSubmission
    );

    // Assert
    var countryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation
        .Single(x => x.CountryDelegationId == submissionResult.CountryDelegationId);

    status.Should().Be(CampaignMarketplaceStatus.PublishingError);
    feedStatus.Should().Be(FeedStatus.ProcessedKO);
    publishedOK.Should().Be(0);
    errorDetail.Should().Contain("Errors");
    errorDetail.Should().Contain("Error 1");
    errorDetail.Should().Contain("Error 2");
    countryDelegation.PublicationStatus.Should().Be(CampaignMarketplaceStatus.PublishingError.ToString());
    countryDelegation.PublicationErrorDetail.Should().Be(errorDetail);
    countryDelegation.SubmissionError.Should().Be(errorDetail);

    busMessage.Should().NotBeNull();
    busMessage.Action.Should().Be(CampaignActions.PublishCampaignMarketplace.ToString());
    busMessage.CampaignStatus.Should().Be(CampaignMarketplaceStatus.PublishingError.ToString());
}
