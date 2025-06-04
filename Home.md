[Fact]
public void FillObjectsProcessResultFeed_ShouldSetPublishedStatus_WhenNoErrors()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
    submissionResult.Update = false;
    var campaignSubmission = CampaignSubmissionFactory.NewCampaignSubmission();
    var campaignGroupSubmission = CampaignGroupSubmissionFactory.NewCampaignGroupSubmission();

    // Añadir CountryDelegation correspondiente
    campaignGroupSubmission.CampaignGroupCountryDelegation = new List<CampaignGroupFeeds.CountryDelegationFeed>
    {
        new()
        {
            CountryDelegationId = submissionResult.CountryDelegationId
        }
    };

    List<MarketplaceResultLine> errors = new(); // sin errores
    List<MarketplaceResultLine> warnings = new(); // sin advertencias

    var feedStatus = FeedStatus.ProcessedKO; // valor inicial, se debe cambiar
    CampaignMarketplaceStatus status;
    CampaignMessage busMessage;
    string errorDetail;
    int publishedOK = 0;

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
    var countryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation.Single(x => x.CountryDelegationId == submissionResult.CountryDelegationId);

    status.Should().Be(CampaignMarketplaceStatus.Published);
    feedStatus.Should().Be(FeedStatus.ProcessedOK);
    publishedOK.Should().Be(1);
    errorDetail.Should().BeEmpty();
    countryDelegation.PublicationStatus.Should().Be(CampaignMarketplaceStatus.Published.ToString());
    countryDelegation.PublicationErrorDetail.Should().BeEmpty();
    countryDelegation.SubmissionError.Should().BeEmpty();
    countryDelegation.PublicationDate.Should().NotBeNull();

    busMessage.Should().NotBeNull();
    busMessage.Action.Should().Be(CampaignActions.PublishCampaignMarketplace);
    busMessage.PublicationStatus.Should().Be(CampaignMarketplaceStatus.Published.ToString());
}
