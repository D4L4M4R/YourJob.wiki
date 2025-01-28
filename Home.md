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




***************************************************




using Ald.Omega.Dispatcher.Application.CampaignPIMPricings;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Commands;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentValidation;
using Infrastructure;
using MediatR;
using Newtonsoft.Json;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Campaign;
using Omega.Business.Models.Campaign.Creation;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;

namespace Ald.Omega.Dispatcher.Application.CampaignPIMImages
{
    public class UpdateMarketplaceImagesCommandHandler : IRequestHandler<UpdateMarketplaceImagesCommand, CommandResult<UpdateMarketplaceImagesResult>>
    {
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
            IMapper mapper)
        {
            _genericValidator = validator ?? throw new ArgumentNullException(nameof(validator));
            _plasmaLogger = plasmaLogger;
            _mapper = mapper;
            _imagesValidator = imagesValidator;
            _campaignRepository = campaignRepository;
            _campaignCosmosDBServices = campaignCosmosDBServices;
        }

        public async Task<CommandResult<UpdateMarketplaceImagesResult>> Handle(UpdateMarketplaceImagesCommand command, CancellationToken cancellationToken = default)
        {
            //Generic validations
            var result = new Dictionary<string, List<string>>();
            var resultValidation = _genericValidator.Validate(command);
            if (!resultValidation.IsValid)
            {
                return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
            }

            //Specific images validations
            var imageCreateCommand = CreateImageCommmand(command.Images.Images, command.Images.OtherImages, command.CampaignSQL.CountryCountryCode, command.MarketplaceId, new List<string>());
            resultValidation = _imagesValidator.Validate(imageCreateCommand);
            if (!resultValidation.IsValid)
            {
                return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
            }

            Dictionary<string, List<int>> operationIds = null;
            //try
            //{
            //    mutex.WaitOne();
            //    if (CheckEqual(command))
            //    {
            //        //_campaignRepository.AddEvolutionUpdateImagesGroups(command.CampaignSQL.Id, source: "Update Marketplace image", notes: $"Image for the marketplace {command.MarketplaceId} are not being modified");
            //        return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(new UpdateMarketplaceImagesResult(UpdateResult.ModificationNotMade, OperationIds: null)));
            //    }
            //    operationIds = _campaignRepository.UpdateMarketplaceImages(command.CampaignSQL.CampaignGroupId, command.CampaignSQL.Id, command.MarketplaceId, command.CampaignSQL.OwnerCountryCode);
            //}
            //catch (Exception ex)
            //{
            //    _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error updating image groups in SQL: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            //    throw;
            //}
            //finally
            //{
            //    mutex.ReleaseMutex();
            //}

            await UpdateInCosmos(command);
            return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(new UpdateMarketplaceImagesResult(UpdateResult.Ok, operationIds)));
        }

        /// <summary>
		/// Create Image commmand
		/// </summary>
		/// <param name="imagesModels"></param>
		/// <param name="otherImagesModels"></param>
		/// <param name="countrySource"></param>
		/// <param name="marketplaceId"></param>
		/// <param name="secondaryMarketplaces"></param>
		/// <returns></returns>
		private ImageCreateCommand CreateImageCommmand(List<ImageModelCreationDTO> imagesModels, List<ImageModelCreationDTO> otherImagesModels, string countrySource, string marketplaceId, List<string> secondaryMarketplaces)
        {
            List<ImageCommand> images = new List<ImageCommand>();
            List<ImageCommand> otherImages = new List<ImageCommand>();

            if (imagesModels?.Any() ?? false)
            {
                foreach (var image in imagesModels)
                {
                    images.Add(new ImageCommand(image.CountryImageId, image.Description, image.View, image.UrlCountry, image.Tags));
                }
            }

            if (otherImagesModels?.Any() ?? false)
            {
                foreach (var image in otherImagesModels)
                {
                    otherImages.Add(new ImageCommand(image.CountryImageId, image.Description, image.View, image.UrlCountry, image.Tags));
                }
            }

            var imageCommand = new ImageCreateCommand(images, otherImages, countrySource, marketplaceId, secondaryMarketplaces);
            return imageCommand;
        }

        //internal virtual protected bool CheckEqual(UpdateMarketplaceImagesCommand command)
        //{
        //    bool priceEqual = true;
        //    var oldImages = _mapper.Map<List<LoanPrice>, List<LoanPriceModel>>(command.CurrentMarketplaceData.CurrentLoanData);
        //    // Check if pricings are equal to the existing ones	
        //    priceEqual = _campaignPricingService.CheckAllPricesEqualToExistingOnes(command.PricingsModel ?? [], oldPricings, command.SalePriceModel ?? new List<SalePriceModel>(), oldSalePrices, command.LoanPriceModel ?? new List<LoanPriceModel>(), oldLoanPrices);
        //    var afmEqual = CompareAFM(command.CurrentMarketplaceData.CurrentAvailableFinanceModes, command.AvailableFinanceModes);
        //    return priceEqual && afmEqual;
        //}

        internal virtual protected async Task UpdateInCosmos(UpdateMarketplaceImagesCommand command)
        {
            //Update in Cosmos				
            try
            {
                var campaignToUpdate = await _campaignCosmosDBServices.GetCampaignByIdAsync(command.CampaignSQL.OmegaId);
                ManageCosmosExistingData(command, campaignToUpdate);
                //update cosmos campaign
                await _campaignCosmosDBServices.UpdatePIMCampaign(campaignToUpdate, campaignToUpdate.CountryDelegationId);
            }
            catch (Exception ex)
            {
                var campaignIdLog = command.CampaignSQL.CountryCountryCode + " " + command.CampaignSQL.OmegaId;
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, errorDescription: "Error updating images in Cosmos.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        internal protected void ManageCosmosExistingData(UpdateMarketplaceImagesCommand command, Campaign campaignToUpdate)
        {
            var upsertingCampaignMarketplace = new CampaignMarketplaceModel()
            {
                MarketplaceId = command.MarketplaceId,
                //Images???
            };
            if (campaignToUpdate.CampaignMarketplaces == null)
            {
                campaignToUpdate.CampaignMarketplaces = [upsertingCampaignMarketplace];
            }
            else
            {
                var campaignMarketplaceToUpdate = campaignToUpdate.CampaignMarketplaces?.SingleOrDefault(x => x.MarketplaceId == command.MarketplaceId);
                //Already exist
                if (campaignMarketplaceToUpdate != null)
                {
                    if (!campaignToUpdate.CampaignMarketplaces.Remove(campaignMarketplaceToUpdate))
                        throw new Exception($"Error when try to remove campaign marketplace {command.MarketplaceId} for PIM put images");
                }
                campaignToUpdate.CampaignMarketplaces.Add(upsertingCampaignMarketplace);
            }
        }
    }
}
