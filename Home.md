El test ha quedado así:

[Fact]
public async Task Run_WhenFeedStatusBecomesProcessedKO_ShouldCallUpdateErrorResponseFlatFile()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

    var errorLines = new List<MarketplaceResultLine>
    {
        new TestMarketplaceResultLine("Error 1")
    };

    // Mock para que GetErrorsByIdentification devuelva errores
    var resultMock = new Mock<MarketplaceResultCampaign>();
    resultMock
        .Setup(x => x.GetErrorsByIdentification(It.IsAny<string>(), EnumErrorType.Error))
        .Returns(errorLines);

    resultMock
        .Setup(x => x.GetErrorsByIdentification(It.IsAny<string>(), EnumErrorType.Warning))
        .Returns(new List<MarketplaceResultLine>());

    //submissionResult.MarketplaceResult = resultMock.Object;

    var offer = new CampaignOfferSQL
    {
        Id = 1,
        InternalCampaignId = 1,
        Status = CampaignOfferStatusEnum.PublishingPendingToProcess.ToString(),
        Campaign = new CampaignSQL("1", 1, "1", new CountrySQL(),
            new CampaignGroupSQL(
                new CarSQL("e", "c", "b", "w", new CampaignParentSQL(1, "sku", "Ford", "Fiesta", "Berlina", 100, 100, "100", "Manual", "Diesel", "Manual", new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"), "sku")),
                "123", true, false, "SKU", "CATEGORY"), InfrastructureConstants.EUR)
    };

    _campaignOfferRepository
        .Setup(x => x.GetBySubmissionId(It.IsAny<int>(), It.IsAny<int>()))
        .ReturnsAsync(new List<CampaignOfferSQL> { offer });

    var called = false;

    _processFeedCampaignOffer
        .Protected()
        .Setup<Task>("UpdateErrorResponseFlatFile", ItExpr.IsAny<SubmissionResult>())
        .Callback(() => called = true)
        .Returns(Task.CompletedTask);

    // Act
    await _processFeedCampaignOffer.Object.Run(submissionResult);

    // Assert
    called.Should().BeTrue();
}

public class TestMarketplaceResultLine : MarketplaceResultLine
{
    public TestMarketplaceResultLine(string errorMessage)
    {
        ErrorMessage = errorMessage;
        LineNumber = 1;
        OriginalRecordNumber = 1;
        ErrorCode = "TEST_CODE";
        ErrorType = "TEST_TYPE";
    }
}


Pero devuelve esto:

Message: 
  Expected called to be True, but found False.

Stack Trace: 
  LateBoundTestFramework.Throw(String message)
  TestFrameworkProvider.Throw(String message)
  DefaultAssertionStrategy.HandleFailure(String message)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(String message, Object[] args)
  BooleanAssertions`1.BeTrue(String because, Object[] becauseArgs)
  ProcessFeedCampaignOfferTest_L0.Run_WhenFeedStatusBecomesProcessedKO_ShouldCallUpdateErrorResponseFlatFile() line 195
  --- End of stack trace from previous location ---