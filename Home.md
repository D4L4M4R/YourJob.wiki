[Fact]
public async Task Run_ShouldCatchExceptionWhenCheckingErrorSkus()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultWithErrors();
    var groupList = new List<CampaignGroupSubmission>();

    _processFeedCampaign
        .Protected()
        .Setup<List<CampaignGroupSubmission>>("GetCampaignGroupsReal", submissionResult.SubmissionId, submissionResult.CountryDelegationId)
        .Returns(groupList);

    _processFeedCampaign
        .Protected()
        .Setup<FeedStatus>("CheckErrorSkus", submissionResult, groupList, FeedStatus.ProcessedOK)
        .Throws(new Exception("Fake cosmos error"));

    _plasmaLogger
        .Setup(x => x.WriteLog(
            submissionResult.FeedSubmissionId,
            LogCodes.SubmitCreateCampaignFeeds,
            "",
            "Error getting the flatfile from cosmos",
            It.Is<string>(msg => msg.Contains("Fake cosmos error"))))
        .Verifiable();

    // Act
    await _processFeedCampaign.Object.Run(submissionResult);

    // Assert
    _plasmaLogger.Verify();
}
