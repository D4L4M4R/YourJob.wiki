[Fact]
public async Task UpdateCampaignsImagesOK_ShouldLogWarning_WhenCountryDelegationIdIsNull()
{
    // ARRANGE
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
    var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234");
    var imageList = new List<Image> { new Image() };

    var batchList = new List<Batch> { new Batch { Id = 123 } };
    var batchIds = new List<int> { 123 };

    campaignImagesData.CampaignGroupCountryDelegations = new List<CampaignGroupCountryDelegation>
    {
        new CampaignGroupCountryDelegation
        {
            PublicationStatus = CampaignMarketplaceStatus.Waiting.ToString()
        }
    };

    _campaignRepository.Setup(x =>
        x.UpdateCampaignCreatedFromProcessingImages(campaignImagesData, It.IsAny<string>(), out It.Ref<List<int>>.IsAny))
        .Callback((CampaignImagesData _, string _, out List<int> output) =>
        {
            output = batchIds;
        });

    _batchRepository.Setup(x => x.GetByListId(batchIds)).Returns(batchList);

    _countryDelegationRepository
        .Setup(x => x.GetCountryDelegationIdByOwnerMarketplaceId(campaignImagesData.OwnerId, MarketplaceEnum.ALDFlex.MarketplaceId))
        .Returns((int?)null);

    // ACT
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, imageList, campaign.CampaignId);

    // ASSERT
    result.Item1.Should().BeTrue();

    _plasmaLogger.Verify(x => x.WriteLog(
        It.Is<string>(s => s.Contains("Process Images")),
        LogCodes.Warning,
        It.IsAny<string>(),
        It.Is<string>(e => e.Contains("No country delegation id")),
        It.IsAny<string>()),
        Times.Once);

    _batchsTopicSender.Verify(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), It.IsAny<int>()), Times.Never);
}
