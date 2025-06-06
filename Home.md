[Fact]
public async Task UpdateCampaignsImagesOK_WhenBatchUpdateExistsButGetByListIdReturnsNull_ShouldSkipBusSend()
{
	// Arrange
	var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2020, "BMW", "Serie 3", "Sedan", "1", "1234");
	var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1234", 2020, "BMW", "Serie 3", "Sedan", 1, "1234");

	var batchUpdate = new List<int> { 999 };

	_campaignRepository.Setup(x =>
		x.UpdateCampaignCreatedFromProcessingImages(It.IsAny<CampaignImagesData>(), It.IsAny<string>(), out batchUpdate))
		.Callback(new UpdateCampaignCreatedFromProcessingImagesCallback((CampaignImagesData _, string _, out List<int> outBatch) =>
		{
			outBatch = batchUpdate;
		}));

	_batchRepository.Setup(x => x.GetByListId(It.IsAny<List<int>>())).Returns((IEnumerable<BatchSQL>)null); // No hay batches

	// Act
	var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, new List<Image>(), "1234");

	// Assert
	result.Item1.Should().BeTrue();
	result.Item2.Should().BeEmpty();

	_batchsTopicSender.Verify(x => x.SendBatchBus(It.IsAny<BatchSQL>(), It.IsAny<int>()), Times.Never);
	_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
}
