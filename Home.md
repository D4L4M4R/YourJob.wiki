[Fact]
public async Task UpdateCampaignsImagesOK_ShouldNotSendBatchBusMessages_WhenBatchUpdateIsEmpty()
{
    // ARRANGE
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
    var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234");
    var imageList = new List<Image> { new Image() };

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
            output = new List<int>(); // Batch vacío
        });

    // ACT
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, imageList, campaign.CampaignId);

    // ASSERT
    result.Item1.Should().BeTrue();
    _batchsTopicSender.Verify(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), It.IsAny<int>()), Times.Never);
}
