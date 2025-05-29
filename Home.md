[Fact]
public void ListAllImages_WithValidImageModelModificationDTO_ShouldReturnMappedImages()
{
    // Arrange
    var dto = new ImageModelModificationDTO
    {
        Images = new List<ImageModelCreationDTO>
        {
            new ImageModelCreationDTO { Index = 0, CountryImageId = "C1" }
        },
        OtherImages = new List<ImageModelCreationDTO>
        {
            new ImageModelCreationDTO { Index = 1, CountryImageId = "C2" }
        }
    };

    var expectedImages = new List<Image>
    {
        new Image { CountryImageId = "C1" },
        new Image { CountryImageId = "C2" }
    };

    _mapper.Setup(m => m.Map<List<Image>>(It.Is<List<ImageModelCreationDTO>>(l => l.Count == 2)))
           .Returns(expectedImages);

    // Act
    var result = _campaignImagesService.Object.ListAllImages(dto);

    // Assert
    result.Should().HaveCount(2);
    result.Should().Contain(i => i.CountryImageId == "C1");
    result.Should().Contain(i => i.CountryImageId == "C2");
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
public void MapImageData_WithValidImage_ShouldMapCorrectly()
{
    // Arrange
    var image = new Image
    {
        Id = "IMG1",
        CountryImageId = "CID1",
        UrlCountry = "http://url",
        StatusImage = InfrastructureConstants.ImageStatus.Created,
        View = "front", // hace que se intente crear ViewTypeEnum
        UrlStorage = "http://storage"
    };

    // Act
    var result = _campaignImagesService.Object.MapImageData(image);

    // Assert
    result.Id.Should().Be("IMG1");
    result.CountryImageId.Should().Be("CID1");
    result.UrlCountry.Should().Be("http://url");
    result.UrlStorage.Should().Be("http://storage");
    result.StatusImage.Should().Be(InfrastructureConstants.ImageStatus.Created);
}

[Fact]
public void MapImageData_WithOnlyViewId_ShouldMapCorrectly()
{
    // Arrange
    var image = new Image
    {
        Id = "IMG2",
        CountryImageId = "CID2",
        UrlCountry = "http://url2",
        ViewId = 5,
        StatusImage = InfrastructureConstants.ImageStatus.SavedBlobStorage
    };

    // Act
    var result = _campaignImagesService.Object.MapImageData(image);

    // Assert
    result.ViewId.Should().Be(5);
    result.StatusImage.Should().Be(InfrastructureConstants.ImageStatus.SavedBlobStorage);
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
