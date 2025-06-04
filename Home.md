[Theory]
[InlineData(false)]
[InlineData(true)]
public void FillObjectsProcessResultFeed_WhenErrorsExist_ShouldSetExpectedStatusBasedOnUpdateFlag(bool update)
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
    submissionResult.Update = update;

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
    var feedStatus = FeedStatus.ProcessedOK;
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

    feedStatus.Should().Be(FeedStatus.ProcessedKO);
    publishedOK.Should().Be(0);
    errorDetail.Should().Contain("Errors");
    errorDetail.Should().Contain("Error 1");
    errorDetail.Should().Contain("Error 2");

    busMessage.Should().NotBeNull();
    busMessage.ErrorDetail.Should().Be(errorDetail);

    if (update)
    {
        status.Should().Be(CampaignMarketplaceStatus.Published);
        busMessage.Action.Should().Be(CampaignActions.UpdateCampaignMarketplace.ToString());
        busMessage.CampaignStatus.Should().Be(CampaignMarketplaceStatus.Published.ToString());
        countryDelegation.PublicationStatus.Should().Be(CampaignMarketplaceStatus.Published.ToString());
    }
    else
    {
        status.Should().Be(CampaignMarketplaceStatus.PublishingError);
        busMessage.Action.Should().Be(CampaignActions.PublishCampaignMarketplace.ToString());
        busMessage.CampaignStatus.Should().Be(CampaignMarketplaceStatus.PublishingError.ToString());
        countryDelegation.PublicationStatus.Should().Be(CampaignMarketplaceStatus.PublishingError.ToString());
    }

    countryDelegation.PublicationErrorDetail.Should().Be(errorDetail);
    countryDelegation.SubmissionError.Should().Be(errorDetail);
}
