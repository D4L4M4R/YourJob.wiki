Tengo en el Handler esto:

		var imagesUpdateCommand = new ImageUpdateCommand(imagesCommand, otherImagesCommand, command.CampaignSQL, command.CampaignCosmos);
		resultValidation = await _imagesModifyValidator.ValidateAsync(imagesUpdateCommand);
		if (!resultValidation.IsValid)
		{
			return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
		}
				
				
Que usa este Command:
				
		public ImageUpdateCommand(List<ImageCommand> images, List<ImageCommand> otherImages, SimplyCampaignSQL campaignSQL, SimplyCosmosCampaign campaign) : base(images, otherImages, campaign?.CountrySource, campaign?.MarketplaceId, campaign?.SecondaryMarketplaces)
		{
			CampaignSQL = campaignSQL;
			Campaign = campaign;
		}
		
Cuyo validador es ImageUpdateCommandValidator.

En el test tengo esto:
		
		
var resultValidation = new FluentValidation.Results.ValidationResult();
var imagesModifyValidator = new Mock<IValidator<ImageUpdateCommand>>();
imagesModifyValidator.Setup(x => x.Validate(It.IsAny<ImageUpdateCommand>())).Returns(resultValidation);


y quiero que cuando en el Handler haga resultValidation.IsValid, me devuelva true. Cómo lo configuro?