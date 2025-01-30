[Fact]
public void CheckEqual_WithSameImages_ReturnsTrue()
{
    // Arrange
    var campaignImagesServiceMock = new Mock<ICampaignImagesService>();
    var handler = InitSut(_campaignImagesServiceParam: campaignImagesServiceMock);

    var currentImages = new List<ImageModelCreationDTO>
    {
        new ImageModelCreationDTO { CountryImageId = "1", Description = "Image1", View = "Front", UrlCountry = "www.google.com" }
    };

    var newImages = new ImageModelModificationDTO
    {
        Images = currentImages,
        OtherImages = new List<ImageModelCreationDTO>()
    };

    var command = new UpdateMarketplaceImagesCommand("marketplace1", new SimplyCosmosCampaign(), new SimplyCampaignSQL(), newImages, currentImages);

    campaignImagesServiceMock
        .Setup(s => s.CheckAllImagesEqualToExistingOnes(currentImages, newImages.Images))
        .Returns(true);

    // Act
    var result = handler.Object.CheckEqual(command);

    // Assert
    result.Should().BeTrue();
}

[Fact]
public void CheckEqual_WithDifferentImages_ReturnsFalse()
{
    // Arrange
    var campaignImagesServiceMock = new Mock<ICampaignImagesService>();
    var handler = InitSut(_campaignImagesServiceParam: campaignImagesServiceMock);

    var currentImages = new List<ImageModelCreationDTO>
    {
        new ImageModelCreationDTO { CountryImageId = "1", Description = "Image1", View = "Front", UrlCountry = "www.google.com" }
    };

    var newImages = new ImageModelModificationDTO
    {
        Images = new List<ImageModelCreationDTO>
        {
            new ImageModelCreationDTO { CountryImageId = "2", Description = "Image2", View = "Back", UrlCountry = "www.example.com" }
        },
        OtherImages = new List<ImageModelCreationDTO>()
    };

    var command = new UpdateMarketplaceImagesCommand("marketplace1", new SimplyCosmosCampaign(), new SimplyCampaignSQL(), newImages, currentImages);

    campaignImagesServiceMock
        .Setup(s => s.CheckAllImagesEqualToExistingOnes(currentImages, newImages.Images))
        .Returns(false);

    // Act
    var result = handler.Object.CheckEqual(command);

    // Assert
    result.Should().BeFalse();
}
