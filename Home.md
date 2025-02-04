_imagesModifyValidator = new Mock<IValidator<ImageUpdateCommand>>();
_imagesModifyValidator.Setup(x => x.Validate(It.IsAny<ImageUpdateCommand>())).Returns((ImageUpdateCommand command) =>
{
    return new ImageUpdateCommandValidator(_clientFactory.Object, _plasmaLogger.Object, _serviceSettings).Validate(command);
});