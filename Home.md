// Arrange
var command = new UpdateMarketplaceImagesCommand(It.IsAny<string>(), _campaignCosmos, campaignSQL, imageModelModificationDTO, currentImagesList);

// Act
var exception = await Assert.ThrowsAsync<ImagesWithErrorException>(async () =>
{
    await sut.Object.Handle(command);
});

// Assert - Verificar el mensaje de la excepción
exception.Message.Should().Contain("Error updating image in the marketplace");

// Assert - Verificaciones de llamadas
sut.Verify(p => p.CheckEqual(command), Times.Once);
_campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
sut.Verify(p => p.ProcessImagesPhysically(command, It.IsAny<bool>()), Times.Once);
sut.Verify(p => p.UpdateInCosmos(It.IsAny<List<Image>>(), It.IsAny<UpdateMarketplaceImagesCommand>()), Times.Never);
_campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
