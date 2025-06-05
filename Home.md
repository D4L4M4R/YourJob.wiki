[Fact]
public async Task Run_WhenFeedStatusIsProcessedKO_ShouldCallUpdateErrorResponseFlatFile()
{
    // Arrange
    var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();

    var campaignOffer = new CampaignOfferSQL
    {
        Id = 5,
        InternalCampaignId = 5,
        Status = CampaignOfferStatusEnum.Published.ToString(),
        Campaign = new CampaignSQL("1", 1, "1", country: new CountrySQL(),
            campaignGroup: new CampaignGroupSQL(
                new CarSQL("engine", "conf", "black", "white",
                    new CampaignParentSQL(1, "sku", "", "", "", 0, 0, "", "", "", "", new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"), "")
                ),
                "1234ABC", true, false, "SKU", "CAT"
            ),
            InfrastructureConstants.EUR)
    };

    _campaignOfferRepository
        .Setup(x => x.GetBySubmissionId(It.IsAny<int>(), It.IsAny<int>()))
        .ReturnsAsync(new List<CampaignOfferSQL> { campaignOffer });

    var processFeedCampaignOffer = new Mock<ProcessFeedCampaignOffer>(
        _campaignRepository.Object,
        _plasmaLogger.Object,
        _countryDelegationRepository.Object,
        _campaignCosmosDBServices.Object,
        _campaignGroupRepository.Object,
        _campaignOfferRepository.Object,
        _flatFileCosmosDBServices.Object,
        _serviceSettings.Object,
        _mailsService.Object,
        _configuration.Object,
        _serviceBusMessageRepository.Object,
        _batchRepository.Object,
        _serviceBusGeneric.Object,
        _batchServiceBusSender.Object)
    {
        CallBase = true
    };

    // Forzamos que FillObjectsProcessResultFeed deje el feed en estado KO
    processFeedCampaignOffer
        .Protected()
        .Setup("FillObjectsProcessResultFeed",
            ItExpr.IsAny<SubmissionResult>(),
            out It.Ref<CampaignOfferStatusEnum>.IsAny,
            ref It.Ref<FeedStatus>.IsAny,
            out It.Ref<CampaignMessage>.IsAny,
            out It.Ref<int>.IsAny,
            out It.Ref<string>.IsAny,
            ItExpr.IsAny<List<MarketplaceResultLine>>(),
            ItExpr.IsAny<List<MarketplaceResultLine>>(),
            ItExpr.IsAny<CampaignOfferSQL>())
        .Callback(new FillObjectsProcessResultFeedDelegate((SubmissionResult _, out CampaignOfferStatusEnum status, ref FeedStatus feedStatus, out CampaignMessage msg, out int count, out string err, List<MarketplaceResultLine> _, List<MarketplaceResultLine> _, CampaignOfferSQL _) =>
        {
            status = CampaignOfferStatusEnum.Published;
            feedStatus = FeedStatus.ProcessedKO;
            msg = new CampaignMessage();
            count = 0;
            err = "";
        }));

    // Mock de método virtual que queremos comprobar
    processFeedCampaignOffer
        .Protected()
        .Setup<Task>("UpdateErrorResponseFlatFile", ItExpr.IsAny<SubmissionResult>())
        .Returns(Task.CompletedTask)
        .Verifiable();

    // Act
    await processFeedCampaignOffer.Object.Run(submissionResult);

    // Assert
    processFeedCampaignOffer
        .Protected()
        .Verify("UpdateErrorResponseFlatFile", Times.Once(), ItExpr.IsAny<SubmissionResult>());
}
