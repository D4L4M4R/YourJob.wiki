[Fact]
public async Task Run_Should_Exit_When_CampaignGroup_Is_Null()
{
    // Arrange
    var submissionId = Guid.NewGuid();

    _campaignGroupRepository
        .Setup(x => x.GetCampaignGroupBySubmissionId(submissionId))
        .ReturnsAsync((CampaignGroupSQL?)null);

    var operation = CreateService();

    // Act
    await operation.Run(submissionId);

    // Assert
    _campaignGroupRepository.Verify(x => x.GetCampaignGroupBySubmissionId(submissionId), Times.Once);
    _requestRepository.Verify(x => x.GetBySubmissionIdAsync(It.IsAny<Guid>()), Times.Never);
}


[Fact]
public async Task Run_Should_LogError_When_GetBySubmissionIdAsync_Throws()
{
    // Arrange
    var submissionId = Guid.NewGuid();
    var campaignGroupSQL = new CampaignGroupSQL();

    _campaignGroupRepository
        .Setup(x => x.GetCampaignGroupBySubmissionId(submissionId))
        .ReturnsAsync(campaignGroupSQL);

    _requestRepository
        .Setup(x => x.GetBySubmissionIdAsync(submissionId))
        .ThrowsAsync(new Exception("DB failure"));

    var operation = CreateService();

    // Act
    await operation.Run(submissionId);

    // Assert
    _plasmaLogger.Verify(x => x.WriteLog(
        submissionId.ToString(),
        LogCodes.Error,
        It.IsAny<string>(),
        It.Is<string>(msg => msg.Contains("Error in ProcessFeedOtherCampaignOperations")),
        It.IsAny<string>()), Times.Once);
}

[Fact]
public async Task Run_Should_Exit_When_Requests_Are_Empty()
{
    // Arrange
    var submissionId = Guid.NewGuid();
    var campaignGroupSQL = new CampaignGroupSQL();

    _campaignGroupRepository
        .Setup(x => x.GetCampaignGroupBySubmissionId(submissionId))
        .ReturnsAsync(campaignGroupSQL);

    _requestRepository
        .Setup(x => x.GetBySubmissionIdAsync(submissionId))
        .ReturnsAsync(new List<Request>());

    var operation = CreateService();

    // Act
    await operation.Run(submissionId);

    // Assert
    _requestRepository.Verify(x => x.GetBySubmissionIdAsync(submissionId), Times.Once);
    _createCampaignService.Verify(x => x.CreateOrderFromCampaigns(It.IsAny<List<FullCampaignSQL>>()), Times.Never);
}
