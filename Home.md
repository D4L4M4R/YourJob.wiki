[Fact]
public async Task UpdateCampaignsImagesOK_WhenSuccess_ShouldReturnTrueAndEmptyString()
{
	// Arrange
	var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
	var campaignSQL = CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234");
	var images = new List<Image> { new Image { Id = "1", CampaignIdOmega = "1234", CountrySource = "ES" } };

	_campaignRepository
		.Setup(r => r.UpdateCampaignImagesOK(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<string>(), out It.Ref<List<int>>.IsAny))
		.Returns(true);

	// Act
	var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignSQL, images, campaign.CampaignId);

	// Assert
	result.Should().Be((true, ""));
}


[Fact]
public async Task ProcessCampaignImages_WithValidImages_ShouldReturnTrue()
{
	// Arrange
	var images = new List<Image> { new Image { Id = "1", CampaignIdOmega = "1234", CountrySource = "ES" } };
	var imagesSQL = new List<ImageSQL> { new ImageSQL("1", "", "-") };
	var resultList = new List<ProcessImageResultModel>();
	var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");

	_imageHelper.Setup(x => x.SendImagesToMarketplace(images[0], campaign)).ReturnsAsync(true);

	// Act
	var result = await _processImages.Object.ProcessCampaignImages(images, imagesSQL, resultList, campaign);

	// Assert
	result.Should().BeTrue();
	resultList.Should().HaveCount(1);
	resultList[0].Success.Should().BeTrue();
}
