[Fact]
public async Task Run_ShouldLogWhenCampaignGroupsAreNull()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

    _processFeedCampaign
        .Protected()
        .Setup<List<CampaignGroupSubmission>>("GetCampaignGroupsReal", ItExpr.IsAny<int>(), ItExpr.IsAny<int>())
        .Returns((List<CampaignGroupSubmission>)null);

    _plasmaLogger
        .Setup(x => x.WriteLog(
            submissionResult.SubmissionId.ToString(),
            LogCodes.SubmitCreateCampaignFeeds,
            "",
            $"There is no campaignsGroupsSQL to process SubmissionId:{submissionResult.SubmissionId} CD:{submissionResult.CountryDelegationId}"))
        .Verifiable();

    // Act
    await _processFeedCampaign.Object.Run(submissionResult);

    // Assert
    _plasmaLogger.Verify();
}
