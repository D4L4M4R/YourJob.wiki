Tengo este test:

        Mock<IValidator<UpdateMarketplaceImagesCommand>> _genericValidator = null;
        Mock<IValidator<ImageCreateCommand>> _imagesCreateValidator = null;
        Mock<IValidator<ImageUpdateCommand>> _imagesModifyValidator = null;
        //Mock<IValidator<PricingModifyCommand>> _validatorPM = null;
        private Fixture _fixture;
        Mock<IPlasmaLogger> _plasmaLogger;
        Mock<ICampaignRepository> _campaignRepository;
        Mock<IMapper> _mapper;
        protected readonly IOptions<ServiceSettings> _serviceSettings;
        Mock<ICampaignImagesService> _campaignImagesService;
        Mock<IImageHelper> _imageHelper;
        Mock<IOptions<AzureStorageConfig>> _azureStorageConfig;
        Mock<IHttpClientFactory> _clientFactory;
        Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        SimplyCosmosCampaign _campaignCosmos;
        private readonly Dictionary<string, List<int>> operations;

        public UpdateMarketplaceImagesCommandHandlerTest_L0()
        {
            _serviceSettings = Options.Create<ServiceSettings>(SettingsFactory.GetServiceSettings());
            operations = new Dictionary<string, List<int>>()
            {
                { "key",new List<int>(){1} }
            };
            _plasmaLogger = new Mock<IPlasmaLogger>(); ;
            _clientFactory = new Mock<IHttpClientFactory>();
            _mapper = new Mock<IMapper>();
            _campaignImagesService = new Mock<ICampaignImagesService>(MockBehavior.Strict);
            _campaignRepository = new Mock<ICampaignRepository>(MockBehavior.Strict);
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
            _imageHelper = new Mock<IImageHelper>(MockBehavior.Strict);
            _azureStorageConfig = new Mock<IOptions<AzureStorageConfig>>(MockBehavior.Strict);

            _fixture = new Fixture();
            _fixture.Inject(1);
            _fixture.Inject<int?>(1);
            _fixture.Inject<double>(1);
            _fixture.Inject<decimal>(1);
            _fixture.Inject<double?>(1);
            _fixture.Inject<decimal?>(1);
            _fixture.Inject("-");
            _fixture.Inject<bool?>(null);

            _campaignCosmos = _fixture.Create<SimplyCosmosCampaign>();

            _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));

            _campaignCosmosDBServices.Setup(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));

            _campaignRepository.Setup(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(operations);
            _campaignRepository.Setup(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()));

            _campaignImagesService.Setup(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<SimplyCosmosCampaign>())).Returns((true, true));

            _imageHelper.Setup(p => p.ProcessImage(It.IsAny<Image>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));

            _genericValidator = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
            _genericValidator.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());

            _imagesCreateValidator = new Mock<IValidator<ImageCreateCommand>>();
            _imagesCreateValidator.Setup(x => x.Validate(It.IsAny<ImageCreateCommand>())).Returns((ImageCreateCommand command) =>
            {
                return new ImageCreateCommandValidator().Validate(command);
            });

            _imagesModifyValidator = new Mock<IValidator<ImageUpdateCommand>>();
            _imagesModifyValidator.Setup(x => x.Validate(It.IsAny<ImageUpdateCommand>())).Returns((ImageUpdateCommand command) =>
            {
                return new ImageUpdateCommandValidator(_clientFactory.Object, _plasmaLogger.Object, _serviceSettings).Validate(command);
            });
        }

        [Fact]
        public async Task Handle_WithValidation_NoImagesInImagesError()
        {
            // arrange
            var errorMessage = "Only one image must be included in 'Images'. Use the Other Images array to include more";
            var validatorCustom = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
            var resultValidation = new FluentValidation.Results.ValidationResult();
            var currentImages = GetImageModelModificationDTO(1, 0).Images;

            validatorCustom.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(resultValidation);

            var sut = InitSut(_genericValidatorParam: validatorCustom);
            var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();

            var command = new UpdateMarketplaceImagesCommand(It.IsAny<string>(), _campaignCosmos, campaignSQL, GetImageModelModificationDTO(0, 0), currentImages);

            // act
            var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
            sut.Verify(p => p.CheckEqual(command), Times.Never);
            sut.Verify(p => p.UpdateInCosmos(It.IsAny<List<Image>>(), It.IsAny<UpdateMarketplaceImagesCommand>()), Times.Never);

            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCountGreaterThanOrEqualTo(1);
            result.Errors.Should().Contain(x => x.Message == errorMessage);
        }
		
Que usa lo siguiente:

    public record UpdateMarketplaceImagesResult(UpdateResult Result, Dictionary<string, List<int>> OperationIds);

    public class UpdateMarketplaceImagesCommand(
        string marketplaceId, 
        SimplyCosmosCampaign campaignCosmos, 
        SimplyCampaignSQL campaignSQL, 
        ImageModelModificationDTO images,
        List<ImageModelCreationDTO> currentImages) : IRequest<CommandResult<UpdateMarketplaceImagesResult>>
    {
        public string MarketplaceId { get; set; } = marketplaceId;

        public ImageModelModificationDTO Images = images;

        public SimplyCampaignSQL CampaignSQL { get; set; } = campaignSQL;

        public SimplyCosmosCampaign CampaignCosmos { get; set; } = campaignCosmos;

        public List<ImageModelCreationDTO> CurrentImages = currentImages;
    }
	
    public class UpdateMarketplaceImagesCommandValidator : AbstractValidator<UpdateMarketplaceImagesCommand>
    {
        public UpdateMarketplaceImagesCommandValidator()
        {
            RuleFor(i => i.CampaignSQL)
                .NotNull()
                .WithErrorCode("CampaignSQL")
                .WithMessage("CampaignSQL must be included");

            RuleFor(i => i.MarketplaceId)
                .NotNull()
                .WithErrorCode("MarketplaceId")
                .WithMessage("MarketplaceId must be included");

            RuleFor(i => i.Images)
                .NotNull()
                .WithErrorCode("Images")
                .WithMessage("Images must be included");

            RuleFor(i => i.Images.Images)
                .NotEmpty()
                .WithErrorCode("Images")
                .WithMessage("You must include at least one image in Images");
        }
    }
	

Y este es el método Handle del manejador:

public async Task<CommandResult<UpdateMarketplaceImagesResult>> Handle(UpdateMarketplaceImagesCommand command, CancellationToken cancellationToken = default)
{
    //Generic validations
    var result = new Dictionary<string, List<string>>();
    var resultValidation = _genericValidator.Validate(command);
    if (!resultValidation.IsValid)
    {
        return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
    }

    Dictionary<string, List<int>> operationIds = null;
    try
    {
        mutex.WaitOne();

        var (updatedUrl, modified) = CheckEqual(command);

        if (!modified)
        {
            _campaignRepository.AddEvolutionUpdateImagesGroups(command.CampaignSQL.Id, source: "Update Marketplace image", notes: $"Image for the marketplace {command.MarketplaceId} are not being modified");
            return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(new UpdateMarketplaceImagesResult(UpdateResult.ModificationNotMade, OperationIds: null)));
        }

        List<ImageCommand> imagesCommand = null;
        List<ImageCommand> otherImagesCommand = null;
        try
        {
            imagesCommand = command.Images.Images?.Count > 0 ? _mapper.Map<List<ImageCommand>>(command.Images.Images) : null;
            otherImagesCommand = command.Images.OtherImages?.Count > 0 ? _mapper.Map<List<ImageCommand>>(command.Images.OtherImages) : null;
        }
        catch (Exception ex)
        {
            _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping images " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            throw;
        }

        var imagesUpdateCommand = new ImageUpdateCommand(imagesCommand, otherImagesCommand, command.CampaignSQL, command.CampaignCosmos);
        resultValidation = _imagesModifyValidator.Validate(imagesUpdateCommand);
        if (!resultValidation.IsValid)
        {
            return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
        }
		//PROCESS PHYSICALLY IF APPLICABLE      
		var imagesToStore = await ProcessImagesPhysically(command, updatedUrl);

		//If any image is in 'ErrorStatus' don't continue! -> not to store in cosmos, not to store in sql (¿?)
		//TODO: OSCAR: Throw a custom exception ImagesWithErrorException (including the images with error (ids)) "Some images couldn't be processed (1,2,3,4...)"

        //PROCESS COSMOS
		await UpdateInCosmos(imagesToStore, command);

        //PROCESS SQL
		operationIds = _campaignRepository.UpdateMarketplaceImages(command.CampaignSQL.CampaignGroupId, command.CampaignSQL.Id, command.MarketplaceId, command.CampaignSQL.OwnerCountryCode);
    }
    catch (ImagesWithErrorException)
    {
        throw;
    }
    catch (Exception ex)
    {
        _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error updating image in the marketplace {command.MarketplaceId}: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
        throw;
    }
    finally
    {
        mutex.ReleaseMutex();
    }

    return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(new UpdateMarketplaceImagesResult(UpdateResult.Ok, operationIds)));
}

Por qué resultValidation.IsValid siempre es true si le estoy pasando al parámetro ImageModelModificationDTO images dos arrays vacíos?