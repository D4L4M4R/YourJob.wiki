Tengo el siguiente test:

public class UpdateMarketplaceImagesCommandHandlerTest_L0
{
    Mock<IValidator<UpdateMarketplaceImagesCommand>> _validator = null;
    Mock<IValidator<ImageCreateCommand>> _imagesValidator = null;
    //Mock<IValidator<PricingModifyCommand>> _validatorPM = null;
    private Fixture _fixture;
    Mock<IPlasmaLogger> _plasmaLogger;
    Mock<ICampaignRepository> _campaignRepository;
    Mock<IMapper> _mapper;
    protected readonly IOptions<ServiceSettings> _serviceSettings;
    //Mock<ICampaignImagesService> _campaignImagesService;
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
        //_campaignImagesService = new Mock<ICampaignImagesService>(MockBehavior.Strict);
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
        
        _validator = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
        _validator.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());

        _imagesValidator = new Mock<IValidator<ImageCreateCommand>>();
        _imagesValidator.Setup(x=> x.Validate(It.IsAny<ImageCreateCommand>())).Returns((ImageCreateCommand command) =>
        {
            return new ImageCreateCommandValidator().Validate(command);
        });
    }

	[Fact]
	public async Task Handle_WithNoValidation_GeneralErrorsInResult()
	{
		// arrange
		var errorMessage = "Error";
		var validatorCustom = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
		var resultValidation = new FluentValidation.Results.ValidationResult()
		{
			Errors = new List<FluentValidation.Results.ValidationFailure>()
			{
				new FluentValidation.Results.ValidationFailure()
				{
					ErrorMessage = errorMessage,
					ErrorCode="100",
					PropertyName="Test"
				}
			}
		};

		validatorCustom.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(resultValidation);

		var sut = InitSut(_validatorParam: validatorCustom);
		var command = _fixture.Create<UpdateMarketplaceImagesCommand>();

		// act
		var result = await sut.Object.Handle(command);

		// assert
		//_campaignRepository.Verify(p => p.AddEvolutionUpdatePricingGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
		_campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
		sut.Verify(p => p.CheckEqual(command), Times.Never);
		sut.Verify(p => p.UpdateInCosmos(command), Times.Never);

		result.IsSuccessful.Should().BeFalse();
		result.Result.Should().BeNull();
		result.Errors.Should().HaveCount(1);
		result.Errors.First().Message.Should().Be(errorMessage);
	}


	private Mock<UpdateMarketplaceImagesCommandHandler> InitSut(Mock<ICampaignCosmosDBServices> _campaignCosmosDBServicesParam = null, Mock<IValidator<UpdateMarketplaceImagesCommand>> _validatorParam = null, Mock<IValidator<ImageCreateCommand>> _imagesValidatorParam = null)
	{
		var sut = new Mock<UpdateMarketplaceImagesCommandHandler>(
			(_validatorParam != null ? _validatorParam.Object : _validator.Object),
			(_imagesValidatorParam != null ? _imagesValidatorParam.Object : _imagesValidator.Object),
			_campaignRepository.Object,
			(_campaignCosmosDBServicesParam != null ? _campaignCosmosDBServicesParam.Object : _campaignCosmosDBServices.Object),
			_plasmaLogger.Object,
			_mapper.Object)
		{
			CallBase = true
		};

		return sut;
	}
}

Esta es la clase del command:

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
	
Y este es el manejador:
	
public class UpdateMarketplaceImagesCommandHandler : IRequestHandler<UpdateMarketplaceImagesCommand, CommandResult<UpdateMarketplaceImagesResult>>
{
    readonly Mutex mutex = new Mutex();
    private readonly IValidator<UpdateMarketplaceImagesCommand> _genericValidator;
    private readonly IValidator<ImagesUpdateCommand> _imagesValidator;
    private readonly ICampaignRepository _campaignRepository;
    private readonly ICampaignCosmosDBServices _campaignCosmosDBServices;
    private readonly IPlasmaLogger _plasmaLogger;
    private readonly IMapper _mapper;
    private readonly ICampaignImagesService _campaignImagesService;

    public UpdateMarketplaceImagesCommandHandler(
        IValidator<UpdateMarketplaceImagesCommand> validator,
        IValidator<ImagesUpdateCommand> imagesValidator,
        ICampaignRepository campaignRepository,
        ICampaignCosmosDBServices campaignCosmosDBServices,
        IPlasmaLogger plasmaLogger,
        IMapper mapper)
    {
        _genericValidator = validator ?? throw new ArgumentNullException(nameof(validator));
        _plasmaLogger = plasmaLogger;
        _mapper = mapper;
        _imagesValidator = imagesValidator;
        _campaignRepository = campaignRepository;
        _campaignCosmosDBServices = campaignCosmosDBServices;
    }
	
	public async Task<CommandResult<UpdateMarketplaceImagesResult>> Handle(UpdateMarketplaceImagesCommand command, CancellationToken cancellationToken = default) {
		...
	}
}

Antes funcionaba pero ahora he añadido al command el parámetro List<ImageModelCreationDTO> currentImages
y ahora cuando lanzo el test me falla y me dice este mensaje de error:

Message: 
  System.ArgumentException : Can not instantiate proxy of class: Ald.Omega.Dispatcher.Application.CampaignPIMImages.UpdateMarketplaceImagesCommandHandler.
  Could not find a constructor that would match given arguments:
  Castle.Proxies.IValidator`1Proxy
  Castle.Proxies.IValidator`1Proxy_1
  Castle.Proxies.ICampaignRepositoryProxy
  Castle.Proxies.ICampaignCosmosDBServicesProxy
  Castle.Proxies.IPlasmaLoggerProxy
  Castle.Proxies.IMapperProxy
   (Parameter 'constructorArguments')
  ---- System.MissingMethodException : Constructor on type 'Castle.Proxies.UpdateMarketplaceImagesCommandHandlerProxy' not found.

Stack Trace: 
  ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
  ProxyGenerator.CreateClassProxy(Type classToProxy, Type[] additionalInterfacesToProxy, ProxyGenerationOptions options, Object[] constructorArguments, IInterceptor[] interceptors)
  CastleProxyFactory.CreateProxy(Type mockType, IInterceptor interceptor, Type[] interfaces, Object[] arguments) line 62
  Mock`1.InitializeInstance() line 309
  Mock`1.OnGetObject() line 323
  Mock.get_Object() line 181
  Mock`1.get_Object() line 281
  UpdateMarketplaceImagesCommandHandlerTest_L0.Handle_WithSameImages_ShouldAddEvolutionButNoModifications() line 171
  --- End of stack trace from previous location ---
  ----- Inner Stack Trace -----
  RuntimeType.CreateInstanceImpl(BindingFlags bindingAttr, Binder binder, Object[] args, CultureInfo culture)
  ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
  
  
 