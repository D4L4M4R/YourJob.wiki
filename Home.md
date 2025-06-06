[Fact]
public async Task ProcessCampaignImages_ShouldReturnTrue_WhenValidImagesAndSQL()
{
    // Arrange
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");

    var image = new Image { CampaignIdOmega = "1234", CountrySource = "ES" };
    var imageSQL = new ImageSQL("id", "1234", "ES");
    var expectedResult = new ProcessImageResultModel();

    _imageHelper.Setup(x =>
        x.ProcessSingleImage(It.IsAny<Image>(), It.IsAny<List<ImageSQL>>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int>()))
        .Returns(expectedResult);

    var resultList = new List<ProcessImageResultModel>();

    // Act
    var result = await _processImages.Object.ProcessCampaignImages(new List<Image> { image }, new List<ImageSQL> { imageSQL }, resultList, campaign);

    // Assert
    result.Should().BeTrue();
    resultList.Should().ContainSingle().Which.Should().Be(expectedResult);
}
