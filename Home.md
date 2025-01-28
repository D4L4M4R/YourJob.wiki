var validatorCustom = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();

var resultValidation = new FluentValidation.Results.ValidationResult();

validatorCustom.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(resultValidation);