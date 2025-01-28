using Ald.Omega.Dispatcher.Application.CampaignPIMImages;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoFixture;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using Infrastructure;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Models.Campaign;
using Omega.Business.Models.Campaign.Creation;
using Omega.Business.Models.Campaign.Modification;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;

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
        //Mock<ICampaignImagesService> _campaignImagesService;
        Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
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

            _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));

            _campaignCosmosDBServices.Setup(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));

            _campaignRepository.Setup(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(operations);

            _validator = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
            _validator.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());

            _imagesValidator = new Mock<IValidator<ImageCreateCommand>>();
            _imagesValidator.Setup(x=> x.Validate(It.IsAny<ImageCreateCommand>())).Returns(new FluentValidation.Results.ValidationResult());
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
            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCount(1);
            result.Errors.First().Message.Should().Be(errorMessage);
        }

        [Fact]
        public async Task Handle_WithNoValidation_ErrorsMoreThanOneImageInImages()
        {
            // arrange
            var errorMessage = "Only one image must be included in 'Images'. Use the Other Images array to include more";
            var validatorCustom = new Mock<IValidator<UpdateMarketplaceImagesCommand>>();
            var resultValidation = new FluentValidation.Results.ValidationResult();

            validatorCustom.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceImagesCommand>())).Returns(resultValidation);

            var sut = InitSut(_validatorParam: validatorCustom);
            var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();

            var command = new UpdateMarketplaceImagesCommand(It.IsAny<string>(), campaignSQL, GetImageModelModificationDTO(3, 0));

            // act
            var result = await sut.Object.Handle(command);

            // assert
            //_campaignRepository.Verify(p => p.AddEvolutionUpdatePricingGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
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

        private Campaign CurrentData(string marketplaceId)
        {
            return new Campaign()
            {
                CampaignMarketplaces = new List<CampaignMarketplaceModel>()
                {
                    new CampaignMarketplaceModel()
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
                images = new ImageModelModificationDTO();
                images.Images = new List<ImageModelCreationDTO>();
                for (int i = 0; i < numberOfImages; i++)
                {
                    images.Images.Add(new ImageModelCreationDTO() { 
                        CountryImageId = "ES",
                        Description = It.IsAny<string>(),
                        View = It.IsAny<string>(),
                        UrlCountry="www.google.com",
                    });
                }
            }

            if (numberOfOtherImages > 0)
            {
                images = new ImageModelModificationDTO();
                images.OtherImages = new List<ImageModelCreationDTO>();
                for (int i = 0; i < numberOfImages; i++)
                {
                    images.OtherImages.Add(new ImageModelCreationDTO()
                    {
                        CountryImageId = "ES",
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
