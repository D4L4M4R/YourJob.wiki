ListAllImages
MapImageData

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
public void MapImageData_WhenInvalidView_ThrowsException()
{
    // Arrange
    var image = new Image { View = "invalid-view" };

    // Act
    Action act = () => _campaignImagesService.Object.MapImageData(image);

    // Assert
    act.Should().Throw<NotImplementedException>();
}
