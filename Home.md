[Fact]
public async Task Run_Should_Handle_EdgeCases_And_ProcessRequestsCorrectly()
{
    // Arrange
    var submissionId = Guid.NewGuid();
    var campaignGroupSQL = new CampaignGroupSQL { /* propiedades necesarias */ };
    var request = new Request
    {
        Campaign = new FullCampaignSQL
        {
            CampaignCountryId = "ES",
            OmegaId = "OMEGA1",
            MarketplaceDelegation = new MarketplaceDelegationSQL(),
            CampaignType = CampaignType.Cars,
            CampaignStatus = CampaignStatus.SoldWithError
        },
        SubmissionId = submissionId,
        Result = new SubmissionResult
        {
            MarketplaceResult = new MarketplaceResultCampaign { Status = FeedStatus.ProcessedKO }
        }
    };

    _campaignGroupRepository
        .Setup(x => x.GetCampaignGroupBySubmissionId(submissionId))
        .ReturnsAsync(campaignGroupSQL);

    _requestRepository
        .Setup(x => x.GetBySubmissionIdAsync(submissionId))
        .ReturnsAsync(new List<Request> { request });

    _createCampaignService
        .Setup(x => x.CreateOrderFromCampaigns(It.IsAny<List<FullCampaignSQL>>()))
        .Returns(Task.CompletedTask);

    var operation = CreateService();

    // Act
    await operation.Run(submissionId);

    // Assert
    _campaignGroupRepository.Verify(x => x.GetCampaignGroupBySubmissionId(submissionId), Times.Once);
    _requestRepository.Verify(x => x.GetBySubmissionIdAsync(submissionId), Times.Once);
    _createCampaignService.Verify(x => x.CreateOrderFromCampaigns(It.IsAny<List<FullCampaignSQL>>()), Times.Once);
    _requestRepository.Verify(x => x.UpdateRequestFeedStatusAsync(request.Id, FeedStatus.ProcessedKO), Times.Once);
}
