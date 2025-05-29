[Fact]
public void UpdateOtherImages_WithBike_ShouldUpdateSuccessfully()
{
    // Arrange
    var campaign = CampaignImagesFactory.GetCampaignWithBikeImageList();

    var matchingCommand = new ImageCommand
    {
        UrlCountry = campaign.BikeOtherImages[0].UrlCountry,
        CountryImageId = campaign.BikeOtherImages[0].CountryImageId
    };

    var images = new List<ImageCommand> { matchingCommand };

    // Act
    var result = _campaignImagesService.Object.UpdateOtherImages(campaign, images);

    // Assert
    result.Should().BeTrue();
    campaign.BikeOtherImages.Should().HaveCount(1);
}
