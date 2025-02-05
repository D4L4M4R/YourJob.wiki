Tengo este Handler:

namespace Ald.Omega.Dispatcher.Application.CampaignPIMImages
{
    public class UpdateMarketplaceImagesCommandHandler : IRequestHandler<UpdateMarketplaceImagesCommand, CommandResult<UpdateMarketplaceImagesResult>>
    {
        readonly Mutex mutex = new Mutex();
        private readonly IValidator<UpdateMarketplaceImagesCommand> _genericValidator;
        private readonly IValidator<ImageCreateCommand> _imagesCreateValidator;
        private readonly IValidator<ImageUpdateCommand> _imagesModifyValidator;
        private readonly ICampaignRepository _campaignRepository;
        private readonly ICampaignCosmosDBServices _campaignCosmosDBServices;
        private readonly IPlasmaLogger _plasmaLogger;
        private readonly IMapper _mapper;
        private readonly ICampaignImagesService _campaignImagesService;
        private readonly IImageHelper _imageHelper;
        private readonly IOptions<AzureStorageConfig> _azureStorageConfig;

        public UpdateMarketplaceImagesCommandHandler(
            IValidator<UpdateMarketplaceImagesCommand> validator,
            IValidator<ImageCreateCommand> imagesValidator,
            IValidator<ImageUpdateCommand> imagesModifyValidator,
            ICampaignRepository campaignRepository,
            ICampaignCosmosDBServices campaignCosmosDBServices,
            IPlasmaLogger plasmaLogger,
            IMapper mapper,
            ICampaignImagesService campaignImagesService,
            IImageHelper imageHelper,
            IOptions<AzureStorageConfig> azureStorageConfig)
        {
            _genericValidator = validator ?? throw new ArgumentNullException(nameof(validator));
            _plasmaLogger = plasmaLogger;
            _mapper = mapper;
            _imagesCreateValidator = imagesValidator;
            _campaignRepository = campaignRepository;
            _campaignCosmosDBServices = campaignCosmosDBServices;
            _campaignImagesService = campaignImagesService;
            _imageHelper = imageHelper;
            _azureStorageConfig = azureStorageConfig;
            _imagesModifyValidator = imagesModifyValidator;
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
                resultValidation = await _imagesModifyValidator.ValidateAsync(imagesUpdateCommand);
                if (!resultValidation.IsValid)
                {
                    return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
                }

                //PROCESS PHYSICALLY IF APPLICABLE      
                var imagesToStore = await ProcessImagesPhysically(command, updatedUrl);

                if (imagesToStore.Any(x => x.StatusImage == ImageStatus.ErrorStatus))
                {
                    var imagesWithErrorStatus = imagesToStore.Where(x => x.StatusImage == ImageStatus.ErrorStatus).Select(x=> x.Id);
                    var idsJoined = string.Join(",", imagesWithErrorStatus);

                    throw new ImagesWithErrorException($"Some images couldn't be processed ({idsJoined})");
                }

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

        internal virtual protected (bool, bool) CheckEqual(UpdateMarketplaceImagesCommand command)
        {
            var (updatedUrl, modified) = _campaignImagesService.ImagesModified(command.Images, command.CampaignSQL.Id, command.CampaignCosmos);
            return (updatedUrl, modified);
        }

        internal virtual protected async Task<List<Image>> ProcessImagesPhysically(UpdateMarketplaceImagesCommand command, bool updateUrl)
        {
            if (updateUrl)
            {
                await _campaignImagesService.DeleteCampaignImagesFromBlob(command.CampaignCosmos);
            }
            var images1 = await ProcessImages(command.Images.Images, "main", updateUrl, command.CampaignSQL, command.CampaignCosmos.Id, command.MarketplaceId);
            var images2 = await ProcessImages(command.Images.OtherImages, "otherImage", updateUrl, command.CampaignSQL, command.CampaignCosmos.Id, command.MarketplaceId);
            return (images1 ?? []).Concat(images2 ?? []).ToList();
        }

        private async Task<List<Image>> ProcessImages(List<ImageModelCreationDTO> images, string fileNameParam, bool updateUrl, SimplyCampaignSQL campaignSQL, string campaignCosmosId, string marketplaceId)
        {
            List<Image> imagesToStore = [];
            for (int i = 0; i < images.Count; i++)
            {
                var fileName = $"{fileNameParam}{i}";
                var image = _mapper.Map<Image>(images[i]);
                image.Id = Guid.NewGuid().ToString();
                image.Date = DateTime.UtcNow;
                image.CampaignId = campaignSQL.CampaignCountryId;
                image.CampaignIdOmega = campaignSQL.OmegaId;
                if (updateUrl)
                {
                    var resultProcessImage = await _imageHelper.ProcessImage(image, _azureStorageConfig.Value, campaignCosmosId, fileName, marketplaceId);
                    if (resultProcessImage.Uploaded)
                    {
                        image.StatusImage = ImageStatus.SavedBlobStorage;
                        image.UrlStorage = resultProcessImage.UrlStorage;
                    }
                    else
                    {
                        image.StatusImage = ImageStatus.ErrorStatus;
                    }
                }
                imagesToStore.Add(image);
            }
            return imagesToStore;
        }

        internal virtual protected async Task UpdateInCosmos(List<Image> imagesParam, UpdateMarketplaceImagesCommand command)
        {
            //Update in Cosmos				
            try
            {
                var campaignToUpdate = await _campaignCosmosDBServices.GetCampaignByIdAsync(command.CampaignSQL.OmegaId);
                ManageCosmosExistingData(command.MarketplaceId, imagesParam, campaignToUpdate);
                await _campaignCosmosDBServices.UpdatePIMCampaign(campaignToUpdate, campaignToUpdate.CountryDelegationId);
            }
            catch (Exception ex)
            {
                var campaignIdLog = command.CampaignSQL.CountryCountryCode + " " + command.CampaignSQL.OmegaId;
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, errorDescription: "Error updating images in Cosmos.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        internal protected void ManageCosmosExistingData(string marketplaceId, List<Image> imagesParam, Campaign campaignToUpdate)
        {
            var upsertingCampaignMarketplace = new CampaignMarketplace()
            {
                MarketplaceId = marketplaceId,
                Images = null//imagesParam (the ones we've already gotten from the process physically
            };
            if (campaignToUpdate.CampaignMarketplaces == null)
            {
                campaignToUpdate.CampaignMarketplaces = [upsertingCampaignMarketplace];
            }
            else
            {
                var campaignMarketplaceToUpdate = campaignToUpdate.CampaignMarketplaces?.SingleOrDefault(x => x.MarketplaceId == marketplaceId);
                //Already exist
                if (campaignMarketplaceToUpdate != null)
                {
                    campaignMarketplaceToUpdate.Images = null;// imagesParam  (the ones we've already gotten from the process physically)
                }
            }
        }
    }
}

Y quiero hacer un test para probar el método ProcessImages y otro para probar el método UpdateInCosmos.

En los test había empezado a hacer lo siguiente:


        [Theory]
        [MemberData(nameof(GetTestData))]
        public async Task ProcessImages(
                            List<ImageModelCreationDTO> images,
                            string fileNameParam,
                            bool updateUrl,
                            SimplyCampaignSQL campaignSQL,
                            string campaignCosmosId,
                            string marketplaceId)
        {
            // Arrange

            // Act

            // Assert
        }

        public static IEnumerable<object[]> GetTestData()
        {
            var fixture = new Fixture(); // AutoFixture para crear datos de prueba

            yield return new object[]
            {
                GetImageModelModificationDTO(1,3),  
                "",                                 
                false,                              
                fixture.Create<SimplyCampaignSQL>(),
                fixture.Create<string>(),           
                Guid.NewGuid().ToString()           
            };
        }


Me ayudas a continuar?