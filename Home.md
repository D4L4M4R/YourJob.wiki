

Tengo estos tests:

namespace Ald.Omega.Dispatcher.Application.Tests.PIM
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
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
            _campaignRepository.Setup(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()));

            _campaignImagesService.Setup(p => p.CheckAllImagesEqualToExistingOnes(It.IsAny<List<ImageModelCreationDTO>>(), It.IsAny<List<ImageModelCreationDTO>>())).Returns(true);

            _validator = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
            _validator.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());

            _imagesValidator = new Mock<IValidator<ImageCreateCommand>>();
            _imagesValidator.Setup(x => x.Validate(It.IsAny<ImageCreateCommand>())).Returns((ImageCreateCommand command) =>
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

        [Fact]
        public async Task Handle_WithSameImages_ShouldAddEvolutionButNoModifications()
        {
            // arrange
            var imageModelModificationDTO = GetImageModelModificationDTO(1, 3);
            var currentImages = imageModelModificationDTO.Images.Concat(imageModelModificationDTO.OtherImages).ToList();
            var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();
            var sut = InitSut();
            var command = new UpdateMarketplaceImagesCommand(It.IsAny<string>(), _campaignCosmos, campaignSQL, imageModelModificationDTO, currentImages);

            sut.Setup(p => p.UpdateInCosmos(It.IsAny<UpdateMarketplaceImagesCommand>()));

            // act
            var result = await sut.Object.Handle(command);

            // assert
            sut.Verify(p => p.CheckEqual(command), Times.Once);
            _campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Once);

            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
            sut.Verify(p => p.UpdateInCosmos(command), Times.Never);
            sut.Verify(p => p.ProcessImagesPhysically(It.IsAny<ImagesUpdateCommand>()), Times.Never);

            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeNull();
            result.Errors.Should().HaveCount(0);
        }

        [Fact]
        public async Task Handle_WithCorrectData_ShouldReturnSuccess()
        {
            // arrange
            var currentImages = GetImageModelModificationDTO(1, 0).Images;
            var newImagesModelModificationDTO = GetImageModelModificationDTO(1, 3);
            var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();
            var sut = InitSut();
            var command = new UpdateMarketplaceImagesCommand(Guid.NewGuid().ToString(), _campaignCosmos, campaignSQL, newImagesModelModificationDTO, currentImages);

            var newImages = _fixture.CreateMany<Image>(newImagesModelModificationDTO.Images.Count + newImagesModelModificationDTO.OtherImages.Count).ToList();
            newImages.ForEach(p => p.Id = Guid.NewGuid().ToString());

            sut.Setup(p => p.UpdateInCosmos(It.IsAny<UpdateMarketplaceImagesCommand>()));
            sut.Setup(p => p.CheckEqual(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(false);

            _mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(newImages);

            // act
            var result = await sut.Object.Handle(command);

            // assert
            sut.Verify(p => p.CheckEqual(command), Times.Once);
            _campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);

            sut.Verify(p => p.ProcessImagesPhysically(It.IsAny<ImagesUpdateCommand>()), Times.Once);
            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);

            sut.Verify(p => p.UpdateInCosmos(command), Times.Once);

            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeEquivalentTo(operations);
            result.Errors.Should().HaveCount(0);
        }

        private Mock<UpdateMarketplaceImagesCommandHandler> InitSut(Mock<ICampaignCosmosDBServices> _campaignCosmosDBServicesParam = null, Mock<IValidator<UpdateMarketplaceImagesCommand>> _validatorParam = null, Mock<IValidator<ImageCreateCommand>> _imagesValidatorParam = null, Mock<ICampaignImagesService> _campaignImagesServiceParam = null)
        {
            var sut = new Mock<UpdateMarketplaceImagesCommandHandler>(
                (_validatorParam != null ? _validatorParam.Object : _validator.Object),
                (_imagesValidatorParam != null ? _imagesValidatorParam.Object : _imagesValidator.Object),
                _campaignRepository.Object,
                (_campaignCosmosDBServicesParam != null ? _campaignCosmosDBServicesParam.Object : _campaignCosmosDBServices.Object),
                _plasmaLogger.Object,
                _mapper.Object,
                (_campaignImagesServiceParam != null ? _campaignImagesServiceParam.Object : _campaignImagesService.Object))
            {
                CallBase = true
            };

            return sut;
        }

        private Campaign CurrentData(string marketplaceId)
        {
            return new Campaign()
            {
                CampaignMarketplaces = new List<CampaignMarketplace>()
                {
                    new CampaignMarketplace()
                    {
                        MarketplaceId = marketplaceId
                    }
                }
            };
        }

        private ImageModelModificationDTO GetImageModelModificationDTO(int numberOfImages, int numberOfOtherImages)
        {
            var images = new ImageModelModificationDTO();
            if (numberOfImages > 0)
            {
                images.Images = new List<ImageModelCreationDTO>();
                for (int i = 0; i < numberOfImages; i++)
                {
                    images.Images.Add(new ImageModelCreationDTO()
                    {
                        CountryImageId = Guid.NewGuid().ToString(),
                        Description = It.IsAny<string>(),
                        View = It.IsAny<string>(),
                        UrlCountry = "www.google.com",
                    });
                }
            }

            if (numberOfOtherImages > 0)
            {
                images.OtherImages = new List<ImageModelCreationDTO>();
                for (int i = 0; i < numberOfOtherImages; i++)
                {
                    images.OtherImages.Add(new ImageModelCreationDTO()
                    {
                        CountryImageId = Guid.NewGuid().ToString(),
                        Description = It.IsAny<string>(),
                        View = It.IsAny<string>(),
                        UrlCountry = "www.google.com",
                    });
                }
            }

            return images;
        }
    }
}


Este handler:

public class UpdateMarketplaceImagesCommandHandler : IRequestHandler<UpdateMarketplaceImagesCommand, CommandResult<UpdateMarketplaceImagesResult>> {
readonly Mutex mutex = new Mutex();
private readonly IValidator<UpdateMarketplaceImagesCommand> _genericValidator;
private readonly IValidator<ImageCreateCommand> _imagesValidator;
private readonly ICampaignRepository _campaignRepository;
private readonly ICampaignCosmosDBServices _campaignCosmosDBServices;
private readonly IPlasmaLogger _plasmaLogger;
private readonly IMapper _mapper;
private readonly ICampaignImagesService _campaignImagesService;

public UpdateMarketplaceImagesCommandHandler(
    IValidator<UpdateMarketplaceImagesCommand> validator,
    IValidator<ImageCreateCommand> imagesValidator,
    ICampaignRepository campaignRepository,
    ICampaignCosmosDBServices campaignCosmosDBServices,
    IPlasmaLogger plasmaLogger,
    IMapper mapper,
    ICampaignImagesService campaignImagesService)
{
    _genericValidator = validator ?? throw new ArgumentNullException(nameof(validator));
    _plasmaLogger = plasmaLogger;
    _mapper = mapper;
    _imagesValidator = imagesValidator;
    _campaignRepository = campaignRepository;
    _campaignCosmosDBServices = campaignCosmosDBServices;
    _campaignImagesService = campaignImagesService;
}
}

Con esta función que quiero testear:

internal virtual protected bool CheckEqual(UpdateMarketplaceImagesCommand command)
{
    var newImages = command.Images.Images.Concat(command.Images.OtherImages).ToList();

    return _campaignImagesService.CheckAllImagesEqualToExistingOnes(command.CurrentImages, newImages);
}

Y este es el UpdateMarketplaceImagesCommand:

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
	
Cómo puedo hacer un test de la función CheckEqual?