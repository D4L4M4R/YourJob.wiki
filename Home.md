[Fact]
public async Task ProcessCampaignImages_WithNullImageList_ShouldReturnFalse()
{
    //ARRANGE
    var resultList = new List<ProcessImageResultModel>();
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");

    //ACT
    var result = await _processImages.Object.ProcessCampaignImages(null, new List<ImageSQL> { new ImageSQL("id", "1234", "ES") }, resultList, campaign);

    //ASSERT
    result.Should().BeFalse();
    resultList.Should().BeEmpty();
}
