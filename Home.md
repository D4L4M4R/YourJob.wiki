[Fact]
public async Task UpdateCampaignsImagesOK_WhenBatchAndCountryDelegationExist_ShouldSendBatch()
{
    // Arrange
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
    var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235");
    var imageList = new List<Image>() { new Image() { CampaignIdOmega = "1234", Id = "1", CountrySource = "ES" } };

    var batchId = 123;
    var batchUpdate = new List<int> { batchId };

    var batch = new Batch() { Id = batchId };

    _campaignRepository.Setup(x => x.UpdateCampaignCreatedFromProcessingImages(It.IsAny<CampaignImagesData>(), It.IsAny<string>(), out batchUpdate))
        .Callback((CampaignImagesData _, string _, out List<int> output) => output = batchUpdate);

    _batchRepository.Setup(x => x.GetByListId(It.IsAny<List<int>>())).Returns(new List<Batch> { batch });

    _countryDelegationRepository.Setup(x => x.GetCountryDelegationIdByOwnerMarketplaceId(It.IsAny<string>(), It.IsAny<int>())).Returns(999);

    _campaignCosmosServices.Setup(x => x.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(campaign);

    _batchsTopicSender.Setup(x => x.SendBatchBus(It.IsAny<Batch>(), It.IsAny<int>())).Returns(Task.CompletedTask).Verifiable();

    // Act
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, imageList, campaign.CampaignId);

    // Assert
    result.Should().Be((true, string.Empty));
    _batchsTopicSender.Verify(x => x.SendBatchBus(It.IsAny<Batch>(), 999), Times.Once);
}
