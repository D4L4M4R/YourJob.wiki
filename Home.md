Tengo en una clase de test configurado lo siguiente:

	Mock<ICampaignImagesService> _campaignImagesService;

	_campaignImagesService.Setup(p => p.ProcessImagesPhysically(It.IsAny<ImagesUpdateCommand>()));


Esta es la firma del método ProcessImagesPhysically:

	Task ProcessImagesPhysically(ImagesUpdateCommand updateImagesCommand);
	
	
Este es mi test:

        [Fact]
        public async Task Handle_WithValidation_MoreThanOneImageInImagesError()
        {
            // arrange
            var errorMessage = "Only one image must be included in 'Images'. Use the Other Images array to include more";
            var validatorCustom = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
            var resultValidation = new FluentValidation.Results.ValidationResult();
            var currentImages = GetImageModelModificationDTO(1, 0).Images;

            validatorCustom.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(resultValidation);

            var sut = InitSut(_validatorParam: validatorCustom);
            var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();

            var command = new UpdateMarketplaceImagesCommand(It.IsAny<string>(), _campaignCosmos, campaignSQL, GetImageModelModificationDTO(3, 0), currentImages);

            // act
            var result = await sut.Object.Handle(command);

            // assert
            //_campaignRepository.Verify(p => p.AddEvolutionUpdatePricingGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
            sut.Verify(p => p.CheckEqual(command), Times.Never);
            sut.Verify(p => p.UpdateInCosmos(command), Times.Never);

            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCountGreaterThanOrEqualTo(1);
            result.Errors.Should().Contain(x => x.Message == errorMessage);
        }
		
		
Y en el handler al que llama el test se llama a esta función:

internal virtual protected async Task ProcessImagesPhysically(ImagesUpdateCommand imagesUpdateCommand)
{
    await _campaignImagesService.ProcessImagesPhysically(imagesUpdateCommand);
}

Pero cuando llama a la línea:

await _campaignImagesService.ProcessImagesPhysically(imagesUpdateCommand);

El test me devuelve lo siguiente:

  Message: 
    Moq.MockException : ICampaignImagesService.ProcessImagesPhysically(ImagesUpdateCommand) invocation failed with mock behavior Strict.
    All invocations on the mock must have a corresponding setup.