[Fact]
public async Task Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn()
{
    // Arrange
    var submissionResult = new SubmissionResult
    {
        SubmissionId = 12,
        CountryDelegationId = 5
    };

    _campaignOfferRepository
        .Setup(x => x.GetBySubmissionId(12, 5))
        .ReturnsAsync(new List<CampaignOfferSQL>()); // vacío

    _processFeedCampaignOffer.CallBase = true;

    // Act
    await _processFeedCampaignOffer.Object.Run(submissionResult);

    // Assert
    _plasmaLogger.Verify();
}
