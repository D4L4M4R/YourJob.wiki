[Fact]
public async Task ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog()
{
    // Arrange
    var campaign = GetCampaign();
    var campaignSQL = GetCampaignSQL();
    var campaignGroupFeed = new CampaignGroupFeeds()
    {
        CampaignGroupCountryDelegation = new List<CountryDelegationFeed>() { new CountryDelegationFeed() { CountryDelegationId = 1, } },
        Campaigns = new List<CampaignFeed>()
        {
            new CampaignFeed("1234", 1, "1", "ES", "ES", "ES", "", 1, "", null, null, "", "Created")
        }
    };

    var batchList = new List<int>();
    List<int> operationsClosed = null;

    _campaignRepository
        .Setup(x => x.SaveCampaignProcessFeedErrorResult(
            campaignGroupFeed,
            It.IsAny<CampaignFeed>(),
            out batchList,
            out operationsClosed,
            It.IsAny<int>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<ActionEvolution>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<int>()
        ));

    _campaignCosmosServices
        .Setup(x => x.UpdateCampaign(campaign, "1"))
        .Returns(Task.FromResult(new Campaign()));

    var action = ActionEvolution.New("error-processing-images");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error", false, action, 1, fromImages: true);

    // Assert
    _campaignCosmosServices.Verify(x => x.UpdateCampaign(campaign, "1"), Times.Once);
}


Message: 
  Moq.MockException : ICampaignRepository.SaveCampaignProcessFeedErrorResult(CampaignGroupFeeds, CampaignGroupFeeds.CampaignFeed, [], null, 1, "OmegaAPI", "", InfrastructureConstants.ActionEvolution, "Created", "ImagesError", null) invocation failed with mock behavior Strict.
  All invocations on the mock must have a corresponding setup.

Stack Trace: 
  FailForStrictMock.Handle(Invocation invocation, Mock mock) line 182
  IInterceptor.Intercept(Invocation invocation) line 27
  Interceptor.Intercept(IInvocation underlying) line 107
  AbstractInvocation.Proceed()
  ICampaignRepositoryProxy.SaveCampaignProcessFeedErrorResult(CampaignGroupFeeds campaignGroup, CampaignFeed campaign, List`1& batchUpdate, List`1& operationsClosed, Int32 countryDelegationId, String source, String notes, ActionEvolution action, String statusFrom, String statusTo, Nullable`1 batchId)
  ProcessResultCampaign.ProcessErrorCampaign(Campaign campaign, CampaignGroupFeeds campaignGroupFeed, String errorMessage, Boolean serviceBusMessage, ActionEvolution action, Int32 countryDelegationId, Boolean fromImages, String notes, Boolean updateCampaignStatus, Nullable`1 batchId) line 110
  ProcessResultCampaignTest_L0.ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog() line 149
  --- End of stack trace from previous location ---