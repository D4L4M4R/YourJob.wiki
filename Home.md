Por qué me da este error en el test

Moq.MockException: 'ICampaignRepository.AddEvolutionUpdateImagesGroups(1, "Update Marketplace image", "Image for the marketplace  are not being modified", null) invocation failed with mock behavior Strict.
All invocations on the mock must have a corresponding setup.'


Si tengo configurado el método AddEvolutionUpdateImagesGroups?

Mock<IValidator<UpdateMarketplaceImagesCommand>> _validator = null;
Mock<IValidator<ImageCreateCommand>> _imagesValidator = null;
//Mock<IValidator<PricingModifyCommand>> _validatorPM = null;
private Fixture _fixture;
Mock<IPlasmaLogger> _plasmaLogger;
Mock<ICampaignRepository> _campaignRepository;
Mock<IMapper> _mapper;
protected readonly IOptions<ServiceSettings> _serviceSettings;
Mock<ICampaignImagesService> _campaignImagesService;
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
    _mapper = new Mock<IMapper>();
    _campaignImagesService = new Mock<ICampaignImagesService>(MockBehavior.Strict);
    _campaignRepository = new Mock<ICampaignRepository>(MockBehavior.Strict);
    _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
    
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
    _campaignRepository.Setup(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int>()));

    _campaignImagesService.Setup(p=> p.CheckAllImagesEqualToExistingOnes(It.IsAny<List<ImageModelCreationDTO>>(), It.IsAny<List<ImageModelCreationDTO>>())).Returns(true);

    _validator = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
    _validator.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());

    _imagesValidator = new Mock<IValidator<ImageCreateCommand>>();
    _imagesValidator.Setup(x=> x.Validate(It.IsAny<ImageCreateCommand>())).Returns((ImageCreateCommand command) =>
    {
        return new ImageCreateCommandValidator().Validate(command);
    });
}