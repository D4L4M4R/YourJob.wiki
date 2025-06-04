[Theory]
[InlineData(true)]
[InlineData(false)]
public async Task Run_WhenNoErrors_ShouldSetPublishedStatus(bool update)
{
    // Arrange
    var campaign = new CampaignSQL
    {
        CampaignCountryId = 1,
        LaunchDate = DateTime.UtcNow,
        OmegaId = "OMEGA-1",
        CampaignGroup = new CampaignGroupSQL
        {
            SKU = "SKU123",
            Car = new CarSQL { CampaignParent = new CampaignParentSQL { SKU = "PARENT123" } }
        }
    };

    var campaignOffer = new CampaignOfferSQL
    {
        Campaign = campaign,
        Status = CampaignOfferStatusEnum.PublishingPendingToProcess.ToString()
    };

    var submissionResult = new SubmissionResult
    {
        SubmissionId = 12,
        CountryDelegationId = 5,
        Country = "ES",
        FeedSubmissionId = "FEED-99",
        Update = update
    };

    var campaignOffers = new List<CampaignOfferSQL> { campaignOffer };

    _campaignOfferRepository
        .Setup(x => x.GetBySubmissionId(submissionResult.SubmissionId, submissionResult.CountryDelegationId))
        .ReturnsAsync(campaignOffers);

    _processFeedCampaignOffer.CallBase = true;

    // Act
    await _processFeedCampaignOffer.Object.Run(submissionResult);

    // Assert
    campaignOffer.Status.Should().Be(CampaignOfferStatusEnum.Published.ToString());
    _plasmaLogger.Verify();
}
