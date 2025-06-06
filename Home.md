[Fact]
public async Task ProcessCampaignImages_WithMatchingImages_ShouldAddToResultListAndReturnTrue()
{
    //ARRANGE
    var resultList = new List<ProcessImageResultModel>();
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");

    var imageList = new List<Image>
    {
        new Image { Id = "matchId", CampaignIdOmega = "1234", CountrySource = "ES" }
    };

    var imageSQLList = new List<ImageSQL>
    {
        new ImageSQL("matchId", "1234", "ES")
    };

    //ACT
    var result = await _processImages.Object.ProcessCampaignImages(imageList, imageSQLList, resultList, campaign);

    //ASSERT
    result.Should().BeTrue();
    resultList.Should().ContainSingle();
    resultList[0].Id.Should().Be("matchId");
}
