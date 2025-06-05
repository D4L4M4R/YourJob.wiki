[Fact]
public async Task Run_WhenFeedStatusBecomesProcessedKO_ShouldCallUpdateErrorResponseFlatFile()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

    // Este campo es el que influye directamente en FeedStatus dentro del método real
    var errorLines = new List<MarketplaceResultLine>
    {
        new TestMarketplaceResultLine
        {
            ErrorType = EnumErrorType.Error.ToString(),
            ErrorCode = "CODE",
            ErrorMessage = "Some error",
            LineNumber = 1,
            OriginalRecordNumber = 1
        }
    };

    // Mock para que GetErrorsByIdentification devuelva errores
    var resultMock = new Mock<MarketplaceResultCampaign>();
    resultMock
        .Setup(x => x.GetErrorsByIdentification(It.IsAny<string>(), EnumErrorType.Error))
        .Returns(errorLines);

    resultMock
        .Setup(x => x.GetErrorsByIdentification(It.IsAny<string>(), EnumErrorType.Warning))
        .Returns(new List<MarketplaceResultLine>());

    submissionResult.MarketplaceResult = resultMock.Object;

    var offer = new CampaignOfferSQL
    {
        Id = 1,
        InternalCampaignId = 1,
        Status = CampaignOfferStatusEnum.Pending.ToString(),
        Campaign = new CampaignSQL("1", 1, "1", new CountrySQL(),
            new CampaignGroupSQL(
                new CarSQL("e", "c", "b", "w", new CampaignParentSQL(1, "sku", "", "", "", 0, 0, "", "", "", "", new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"), "")),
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
    called.Should().BeTrue("UpdateErrorResponseFlatFile debe ejecutarse si hay errores en el resultado del marketplace");
}
