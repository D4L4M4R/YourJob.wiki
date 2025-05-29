[Fact]
public async Task ValidatePutImages_WhenValidatorThrows_ShouldLogAndThrow()
{
    // Arrange
    var command = new Fixture().Create<ImageUpdateCommand>();
    _imagesUpdateValidator.Setup(v => v.ValidateAsync(It.IsAny<ImageUpdateCommand>(), default))
                          .ThrowsAsync(new Exception("validation failure"));

    // Act
    Func<Task> act = async () => await _campaignImagesService.Object.ValidatePutImages(command);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("*validation failure*");
    _plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), LogCodes.Error, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
}


[Fact]
public void FillAllImagesInFullCampaignSQL_WhenMappingFails_ShouldThrow()
{
    // Arrange
    var campaign = new Campaign
    {
        I18NItems = new List<I18nItems> { CampaignImagesFactory.GetI18nItem() }
    };
    var campaignSQL = new CampaignSQL();

    _campaignImagesService.Setup(s => s.MapImageSQL(It.IsAny<Image>())).Throws(new NotImplementedException("View mapping error"));

    // Act
    Action act = () => _campaignImagesService.Object.FillAllImagesInFullCampaignSQL(campaign, campaignSQL);

    // Assert
    act.Should().Throw<NotImplementedException>().WithMessage("*View mapping error*");
}

[Fact]
public void FillAllImagesData_WhenMappingFails_ShouldThrow()
{
    // Arrange
    var campaign = new Campaign
    {
        I18NItems = new List<I18nItems> { CampaignImagesFactory.GetI18nItem() }
    };
    var campaignData = new CampaignData();

    _campaignImagesService.Setup(s => s.MapImageData(It.IsAny<Image>())).Throws(new NotImplementedException("View mapping error"));

    // Act
    Action act = () => _campaignImagesService.Object.FillAllImagesData(campaign, campaignData);

    // Assert
    act.Should().Throw<NotImplementedException>().WithMessage("*View mapping error*");
}

[Fact]
public void ListAllImages_WhenMapperFails_ShouldThrow()
{
    // Arrange
    var dto = CampaignImagesFactory.GetImageModelModificationDTO();
    _mapper.Setup(m => m.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>()))
           .Throws(new AutoMapperMappingException("Mapping failed"));

    // Act
    Action act = () => _campaignImagesService.Object.ListAllImages(dto);

    // Assert
    act.Should().Throw<AutoMapperMappingException>().WithMessage("*Mapping failed*");
}


[Fact]
public void MapImageSQL_WhenInvalidView_ThrowsException()
{
    // Arrange
    var image = new Image { View = "unknown-view" }; // No mapeable

    // Act
    Action act = () => _campaignImagesService.Object.MapImageSQL(image);

    // Assert
    act.Should().Throw<NotImplementedException>();
}

[Fact]
public void MapImageData_WhenInvalidView_ThrowsException()
{
    // Arrange
    var image = new Image { View = "invalid-view" };

    // Act
    Action act = () => _campaignImagesService.Object.MapImageData(image);

    // Assert
    act.Should().Throw<NotImplementedException>();
}


[Fact]
public async Task DeleteCampaignImagesFromBlob_WithEmptyId_ShouldThrowArgumentException()
{
    // Arrange
    var images = new List<Image>();

    // Act
    Func<Task> act = async () => await _campaignImagesService.Object.DeleteCampaignImagesFromBlob(images, "");

    // Assert
    await act.Should().ThrowAsync<ArgumentException>().WithMessage("*cannot be null or whitespace*");
}


[Fact]
public async Task SetAllImages_WhenProcessMainImageThrows_ShouldThrow()
{
    // Arrange
    var campaign = CampaignImagesFactory.GetCampaignImageList();
    var images = CampaignImagesFactory.GetValidImageCommandList();

    _campaignImagesService.Setup(p => p.ProcessMainImage(It.IsAny<ImageCommand>(), It.IsAny<SimplyCosmosCampaign>()))
                          .ThrowsAsync(new Exception("Main image error"));

    // Act
    Func<Task> act = async () => await _campaignImagesService.Object.SetAllImages(campaign, images, true);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("*Main image error*");
}


[Fact]
public void UpdateOtherImages_BikeImagesNotFound_ShouldThrow()
{
    // Arrange
    var campaign = CampaignImagesFactory.GetCampaignWithBikeImageList();
    campaign.BikeOtherImages = new List<Image>(); // vacía para forzar el fallo en First()
    var images = new List<ImageCommand>
    {
        new ImageCommand { UrlCountry = "notfound", CountryImageId = "unknown" }
    };

    // Act
    Action act = () => _campaignImagesService.Object.UpdateOtherImages(campaign, images);

    // Assert
    act.Should().Throw<InvalidOperationException>(); // Provocado por First() sin match
}
