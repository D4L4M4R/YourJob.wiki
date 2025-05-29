[Fact]
public void FillAllImagesInFullCampaignSQL_ShouldMapAndSetImages()
{
    // Arrange
    var campaign = new Campaign { I18NItems = new List<I18nItems> { CampaignImagesFactory.GetI18nItem() } };
    var campaignSQL = new CampaignSQL();

    _campaignImagesService.Setup(s => s.MapImageSQL(It.IsAny<Image>())).Returns(new ImageSQL("-", "-", "-", InfrastructureConstants.ImageStatus.Created));

    // Act
    _campaignImagesService.Object.FillAllImagesInFullCampaignSQL(campaign, campaignSQL);

    // Assert
    campaignSQL.Images.Should().NotBeNull();
    campaignSQL.Images.Should().NotBeEmpty();
}


[Fact]
public void FillAllImagesData_ShouldMapImagesToCampaignData()
{
    // Arrange
    var campaign = new Campaign { I18NItems = new List<I18nItems> { CampaignImagesFactory.GetI18nItem() } };
    var campaignData = new CampaignData();

    _campaignImagesService.Setup(s => s.MapImageData(It.IsAny<Image>())).Returns(new CampaignData.ImageData("-", "-", "-", 1, null));

    // Act
    _campaignImagesService.Object.FillAllImagesData(campaign, campaignData);

    // Assert
    campaignData.Images.Should().NotBeNull();
    campaignData.Images.Should().NotBeEmpty();
}

[Fact]
public void MapImageSQL_WithValidView_ShouldMapCorrectly()
{
    // Arrange
    var image = new Image { Id = "1", CountryImageId = "C1", UrlCountry = "http://img", View = "top" };
    
    // Act
    var result = _campaignImagesService.Object.MapImageSQL(image);

    // Assert
    result.CountryImageId.Should().Be("C1");
    result.UrlCountry.Should().Be("http://img");
}


[Fact]
public async Task DeleteCampaignImagesFromBlob_WithValidParams_ShouldCallHelper()
{
    // Arrange
    var images = new List<Image> { new Image() };
    var campaignId = "C123";
    _imageHelper.Setup(h => h.DeleteImagesFromBlob(images, It.IsAny<AzureStorageConfig>(), campaignId)).ReturnsAsync(true);

    // Act
    var result = await _campaignImagesService.Object.DeleteCampaignImagesFromBlob(images, campaignId);

    // Assert
    result.Should().BeTrue();
}


[Fact]
public async Task SetAllImages_WithUpdateUrlFalse_ShouldCallUpdateMethods()
{
    // Arrange
    var campaign = CampaignImagesFactory.GetCampaignImageList();
    var images = CampaignImagesFactory.GetValidImageCommandList();

    _campaignImagesService.Setup(s => s.UpdateMainImage(It.IsAny<ImageCommand>(), It.IsAny<SimplyCosmosCampaign>())).Returns(true);
    _campaignImagesService.Setup(s => s.UpdateOtherImages(It.IsAny<SimplyCosmosCampaign>(), It.IsAny<List<ImageCommand>>())).Returns(true);

    // Act
    var result = await _campaignImagesService.Object.SetAllImages(campaign, images, updateUrl: false);

    // Assert
    result.Should().BeEmpty();
}


[Fact]
public void UpdateOtherImages_WithBike_ShouldUpdateSuccessfully()
{
    // Arrange
    var campaign = CampaignImagesFactory.GetCampaignWithBikeImageList();
    var images = CampaignImagesFactory.GetValidImageCommandList();

    // Act
    var result = _campaignImagesService.Object.UpdateOtherImages(campaign, images);

    // Assert
    result.Should().BeTrue();
    campaign.BikeOtherImages.Should().HaveCount(images.Count);
}
