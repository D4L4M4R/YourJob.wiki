Ahora tengo que cubrir esta clase:

using Ald.Omega.Dispatcher.Application.CampaignImages;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentValidation;
using ImageProcessor.Models;
using Infrastructure;
using Omega.Business.Extensions;
using MarketplaceCommunicator.Helpers;
using MarketplaceCommunicator.Models;
using Microsoft.Extensions.Options;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Campaign.Creation;
using Omega.Business.Models.Campaign.Modification;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using Microsoft.EntityFrameworkCore;
using Ald.Omega.Dispatcher.Application.Campaigns;
using static Ald.Omega.Dispatcher.Application.Interfaces.ICampaignImagesService;

[assembly: InternalsVisibleTo("XUnitTestPlasma2API"), InternalsVisibleTo("Plasma2API.Services.Test")]
namespace Ald.Omega.Dispatcher.Application.Services
{
    /// <summary>
    /// Business operations for campaigns
    /// </summary>
    public class CampaignImagesService : ICampaignImagesService
    {
        /// <summary>
        /// Log service
        /// </summary>
        private readonly IPlasmaLogger _plasmaLogger;
        
        /// <summary>
        /// AutoMapper
        /// </summary>
        private readonly IMapper _mapper;
        
        /// <summary>
        /// Image helper
        /// </summary>
        private readonly IImageHelper _imageHelper;

        /// <summary>
        /// Azure storage Config
        /// </summary>
        private readonly AzureStorageConfig _azureStorageConfig;
        
        /// <summary>
        /// Http client factory
        /// </summary>
        private readonly IHttpClientFactory _httpClientFactory;

        /// <summary>
        /// Campaign CosmosDB Services
        /// </summary>
        private readonly ICampaignCosmosDBServices _campaignCosmoServices;
        
        /// <summary>
        /// Campaign repository
        /// </summary>
        private readonly ICampaignRepository _campaignRepository;

        /// <summary>
        /// Image update validator
        /// </summary>
        private readonly IValidator<ImageUpdateCommand> _imagesUpdateValidator;
        /// <summary>
        /// Service settings
        /// </summary>
        private readonly IOptions<ServiceSettings> _serviceSettings;

        public CampaignImagesService(IPlasmaLogger plasmaLogger, IMapper mapper, IImageHelper imageHelper, IOptions<AzureStorageConfig> azureStorageConfig, IHttpClientFactory httpClientFactory, ICampaignCosmosDBServices cosmosService, ICampaignRepository campaignRepository, IValidator<ImageUpdateCommand> imagesUpdateValidator, IOptions<ServiceSettings> serviceSettings)
        {
            _plasmaLogger = plasmaLogger;
            _mapper = mapper;
            _imageHelper = imageHelper;
            _azureStorageConfig = azureStorageConfig.Value;
            _httpClientFactory = httpClientFactory;
            _campaignCosmoServices = cosmosService;
            _campaignRepository = campaignRepository;
            _imagesUpdateValidator = imagesUpdateValidator;
            _serviceSettings = serviceSettings;
        }

		/// <summary>
		/// Validates if the images are modified
		/// </summary>
		/// <param name="images"></param>
		/// <param name="campaignId"></param>
		/// <param name="imagesOld">Images old from the campaign for the PUT images or from the campaignMarketplace for PUTImages customization</param>
		/// <returns></returns>
		public virtual (bool, bool) ImagesModified(ImageModelModificationDTO images, int campaignId, List<Image> imagesOld)
		{
			var modifiedUrl = false;
			var updated = false;

			ArgumentNullException.ThrowIfNull(images);
			ArgumentNullException.ThrowIfNull(images.Images);

			var imageCosmos = ListAllImages(images);
			//Different number, updated url and global updated => true
			if (imageCosmos?.Count != imagesOld?.Count())
			{
				return (true, true);
			}
			//Compare 1 to 1
			for (int i = 0; i < imageCosmos.Count; i++)
			{
				var image = imageCosmos[i];
				if (image != null)
				{
					var imageAux = imagesOld[i];
					if (image.CountryImageId == imageAux.CountryImageId && image.UrlCountry == imageAux.UrlCountry)
					{
						if (CompareTags(imageAux.Tags, image.Tags) || (imageAux.Description != image.Description) || (imageAux.View != image.View))
						{
							updated = true;
						}
					}
					else
					{
						updated = true;
						//If some image is new we have to process them too
						modifiedUrl = true;
					}
					if (!imagesOld.Any(x => x.UrlCountry == image.UrlCountry))
					{
						modifiedUrl = true;
					}
				}
			}
			return (modifiedUrl, updated);
		}



		/// <summary>
		/// Put images - Validation using validator, using validator to validate them physically
		/// </summary>
		/// <param name="omegaCampaignId"></param>
		/// <param name="images"></param>
		/// <param name="simplyCampaignSQL"></param>
		/// <param name="campaign"></param>
		/// <param name="countryClaim"></param>
		/// <param name="imagesUpdateCommand"></param>
		/// <param name="forceUpdate"></param>
		/// <returns></returns>
		public virtual async Task<(PutImagesResult, Dictionary<string, List<string>>, ImageUpdateCommand)> PutImagesValidation(string omegaCampaignId, ImageModelModificationDTO images, SimplyCampaignSQL simplyCampaignSQL, SimplyCosmosCampaign campaign, string countryClaim, bool forceUpdate)
		{
			List<ImageCommand> imagesCommand = null;
			List<ImageCommand> otherImagesCommand = null;
			try
			{
				imagesCommand = images.Images?.Count > 0 ? _mapper.Map<List<ImageCommand>>(images.Images) : null;
				otherImagesCommand = images.OtherImages?.Count > 0 ? _mapper.Map<List<ImageCommand>>(images.OtherImages) : null;
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping images " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			//Validation
			var imagesUpdateCommand = new ImageUpdateCommand(imagesCommand, otherImagesCommand, simplyCampaignSQL, campaign);
			//Validate Command
			var validationErrorDescriptionImagesUpdate = await ValidatePutImages(imagesUpdateCommand);
            if (validationErrorDescriptionImagesUpdate?.Count > 0)
            {
                return (PutImagesResult.Failure, validationErrorDescriptionImagesUpdate, imagesUpdateCommand);
            }
			
            //Review if there are some modifications and if we need to update the url too
			if (!forceUpdate)
			{
				try
				{
					(bool updatedUrl,bool modified) = ImagesModified(images, simplyCampaignSQL.Id, campaign.Images);
                    if (!modified)
                    {
                        return (PutImagesResult.NotModified, null, null);
                    }
                    else
                    {
                        if (updatedUrl)
                            return (PutImagesResult.ModifiedWithUrl, null, imagesUpdateCommand);
                        else
                            return (PutImagesResult.ModifiedWithoutUrl, null, imagesUpdateCommand);
                    }
				}
				catch (Exception ex)
				{
					_plasmaLogger.WriteLog(simplyCampaignSQL.OmegaId, LogCodes.Error, errorDescription: $"Error validating images. Checking ImagesModified.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					throw;
				}
			}
			else
			{
				return (PutImagesResult.ModifiedWithUrl, null, imagesUpdateCommand);
			}
			
		}

		/// <summary>
		/// Check: 
		/// - if quantity <= 0 -> Result false
		/// - If until utc date less than today or greater than new 7 days -> Result false
		/// </summary>
		/// <param name="command"></param>
		/// <returns></returns>
		public async virtual Task<Dictionary<string, List<string>>> ValidatePutImages(ImageUpdateCommand command)
		{
			var validationErrorDescription = new Dictionary<string, List<string>>();

			try
			{
				var result = await _imagesUpdateValidator.ValidateAsync(command);

				if (!result.IsValid)
				{
					foreach (var error in result.Errors)
					{
						validationErrorDescription.AddItem(error.ErrorCode, error.ErrorMessage);
					}
				}
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error in ValidateAllowPut: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			return validationErrorDescription;
		}

		/// <summary>
		/// NO DELETE RELEASE USING - Get the content of an attached file as a base64 string
		/// </summary>
		/// <param name="ms"></param>
		/// <returns></returns>
		internal protected virtual string GetStrinBase64Attach(Stream ms)
        {
            byte[] bytes = new byte[ms.Length];
            ms.Position = 0;
            ms.Read(bytes, 0, int.Parse(ms.Length.ToString()));
            string base64String = Convert.ToBase64String(bytes, 0, bytes.Length);

            return base64String;
        }

        /// <summary>
        /// Do the process of adding all the images to the campaign sql
        /// </summary>
        /// <param name="campaign"></param>
        /// <param name="campaignSQL"></param>
        internal protected virtual void FillAllImagesInCampaignSQL(SimplyCosmosCampaign campaign, SimplyCampaignSQL campaignSQL)
        {
            if(campaign.Images?.Any()??false)
                campaignSQL.SetImages(campaign.Images.Select(x => MapImageSQL(x))); 
        }

        /// <summary>
        /// Do the process of adding all the images to the campaign sql
        /// </summary>
        /// <param name="campaign"></param>
        /// <param name="campaignSQL"></param>
        internal virtual void FillAllImagesInFullCampaignSQL(Campaign campaign, CampaignSQL campaignSQL)
        {
            var imagesSQL = new List<ImageSQL>();
            var images = new List<Image>();

            if (campaign.I18NItems?.Any() ?? false)
            {
                campaign.I18NItems.ForEach(x => images.AddRange(ListAllImages(x)));
            }

            imagesSQL = images.Select(x => MapImageSQL(x)).ToList();
            campaignSQL.SetImages(imagesSQL);
        }

        /// <summary>
        /// Do the process of adding all the images to the campaign data
        /// </summary>
        /// <param name="campaign"></param>
        /// <param name="campaignData"></param>
        public virtual void FillAllImagesData(Campaign campaign, CampaignData campaignData)
        {
            var imagesSQL = new List<CampaignData.ImageData>();
            var images = new List<Image>();

            if (campaign.I18NItems != null)
            {
                campaign.I18NItems.ForEach(x => images.AddRange(ListAllImages(x)));
            }

            imagesSQL = images.Select(x => MapImageData(x)).ToList();
            campaignData.Images = imagesSQL;
        }

        /// <summary>
        /// List all the images of an I18nItems
        /// </summary>
        /// <param name="item"></param>
        /// <returns></returns>
        private List<Image> ListAllImages(I18nItems item)
        {
            List<Image> result = new List<Image>();

            if (item.Car != null)
            {
                if (item.Car.Images?.Any() ?? false)
                    result.AddRange(item.Car.Images);
                if (item.Car.OtherImages?.Any() ?? false)
                    result.AddRange(item.Car.OtherImages);
            }
            if (item.Bike != null)
            {
                if (item.Bike.Images?.Any() ?? false)
                    result.AddRange(item.Car.Images);
                if (item.Bike.OtherImages?.Any() ?? false)
                    result.AddRange(item.Car.OtherImages);
            }

            return result;
        }

        /// <summary>
        /// Add all the images to the sql entity
        /// </summary>
        /// <param name="image"></param>
        internal protected virtual ImageSQL MapImageSQL(Image image)
        {
            int? view = null;

            if (image.ViewId.HasValue)
            {
                view = image.ViewId.Value;             
            }
            if (!string.IsNullOrEmpty(image.View))
            {
                try
                {
                    view = ViewTypeEnum.New(image.View).Code;
                }
                catch (NotImplementedException ex)
                {
                    _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping ViewTypeEnum " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    throw;
                }
            }

            var imageSQL = new ImageSQL(image.Id, image.CountryImageId, image.UrlCountry, statusImage: image.StatusImage, viewId: view, urlStorage: image.UrlStorage);

            return imageSQL;                        
        }

        /// <summary>
        /// Add all the images to the sql entity
        /// </summary>
        /// <param name="image"></param>
        internal protected virtual CampaignData.ImageData MapImageData(Image image)
        {
            int? view = null;

            if (image.ViewId.HasValue)
            {
                view = image.ViewId.Value;
            }
            if (!string.IsNullOrEmpty(image.View))
            {
                try
                {
                    view = ViewTypeEnum.New(image.View).Code;
                }
                catch (NotImplementedException ex)
                {
                    _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping ViewTypeEnum " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    throw;
                }
            }

            var imageSQL = new CampaignData.ImageData(image.Id, image.CountryImageId, image.UrlCountry, statusImage: image.StatusImage, viewId: view, urlStorage: image.UrlStorage);

            return imageSQL;
        }


		/// <summary>
		/// Put Images
		/// Get from cosmos,
		/// Process the image in storage is the url changed
		/// Replace in the cosmos entity, update in cosmos
		/// Replace in SQL and generate request
		/// </summary>       
		/// <param name="updateImagesCommand"></param>
		/// <param name="updatedUrl"></param>
		/// <param name="batchId"></param>
		/// <returns></returns>
		/// <exception cref="ImagesWithErrorException">When some image couldn't be processed</exception>
		public async Task<(List<ImageCommand>, Dictionary<string, List<int>>)> PutImages(ImageUpdateCommand updateImagesCommand, bool updatedUrl, int? batchId = null)
		{
			Dictionary<string, List<int>> operationIds;
			var campaign = updateImagesCommand.Campaign;
			var images = updateImagesCommand.AllImages;
			var campaignSQL = updateImagesCommand.CampaignSQL;

			Campaign campaignToModify;

			try
			{
				campaignToModify = await _campaignCosmoServices.GetCampaignByIdAsync(campaign.Id);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaign.Id, LogCodes.Warning, errorDescription: $"Error updating images cosmos. exception: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			if (campaignToModify == null)
			{
				throw new ArgumentNullException($"Campaign {campaign.Id} {campaign.CountryDelegationId} doesn't exist");
			}

			await ProcessImagesPhysically(updateImagesCommand, updatedUrl);

			if (campaignToModify.I18NItems[0].Car != null)
			{
				campaignToModify.I18NItems[0].Car.Images = campaign.CarMainImage;
				campaignToModify.I18NItems[0].Car.OtherImages = campaign.CarOtherImages;
			}
			else if (campaignToModify.I18NItems[0].Bike != null)
			{
				campaignToModify.I18NItems[0].Bike.Images = campaign.BikeMainImage;
				campaignToModify.I18NItems[0].Bike.OtherImages = campaign.BikeOtherImages;
			}
			try
			{
				await _campaignCosmoServices.UpdateCampaign(campaignToModify, campaign.CountryDelegationId);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaign.Id, LogCodes.Warning, errorDescription: $"Error updating images cosmos. exception: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}

			//SQL stuff
			FillAllImagesInCampaignSQL(campaign, campaignSQL);
			try
			{
				operationIds = _campaignRepository.UpdateImagesWithRequest(campaignSQL, true, batchId);
			}			
			catch (Exception ex)
			{
                string error = $"Error updating images sql. exception: {ex.Message}";

				if (ex is DbUpdateConcurrencyException)
                {
					error = $"Concurrency Exception: Error updating images sql. exception: {ex.Message}";
				}
				_plasmaLogger.WriteLog(campaign.Id, LogCodes.Error, errorDescription: error, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			return (images, operationIds);
		}

		/// <summary>
		/// To process images physically
		/// </summary>
		/// <param name="updateImagesCommand"></param>
		/// <param name="updateUrl"></param>
		/// <returns></returns>
		public async Task ProcessImagesPhysically(ImageUpdateCommand updateImagesCommand, bool updateUrl)
		{
			var campaign = updateImagesCommand.Campaign;
			var images = updateImagesCommand.AllImages;

			try
			{
				var result = await SetAllImages(campaign, images, updateUrl);
				if ((result?.Any() ?? false) && (result.Any(p => !p.ResultProcess.Uploaded)))
				{
					throw new ImagesWithErrorException(result.Where(p => !p.ResultProcess.Uploaded));
				}
			}
			catch (ImagesWithErrorException)
			{
				throw;
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaign.Id, LogCodes.Warning, errorDescription: $"Error updating images cosmos. exception: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}

		/// <summary>
		/// Delete the images of a campaign from the blob storage
		/// </summary>
		/// <param name="images">Images to delete</param>
		/// <param name="campaignCosmosId">Campaign cosmos id</param>
		/// <returns></returns>
		public async Task<bool> DeleteCampaignImagesFromBlob(List<Image> images, string campaignCosmosId)
		{
			if (string.IsNullOrWhiteSpace(campaignCosmosId))
			{
				throw new ArgumentException($"'{nameof(campaignCosmosId)}' cannot be null or whitespace.", nameof(campaignCosmosId));
			}

			return await _imageHelper.DeleteImagesFromBlob(images, _azureStorageConfig, campaignCosmosId);
		}		
		/// <summary>
		/// JobController -  Get campaigns in PendingProcessImages more than 30 mins.
		/// </summary>
		/// <param name="dateToCompare">Now date</param>
		/// <param name="periodicity">range of time from function execution to next execution </param>
		/// <returns></returns>
		public async Task<List<int>> GetProcessingImagesCampaigns(DateTime dateToCompare, int periodicity)
		{
			//Get campaigns ids with PendingProcessImages status            
			try
			{
				var campaignsIds = await _campaignRepository.GetProcessingImagesCampaigns(dateToCompare, periodicity);

				if (campaignsIds?.Any() ?? false)
				{
					return campaignsIds;
				}
				return null;
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, string.Empty, errorDescription: $" Error getting pending process images of campaigns.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}	
          

		private async Task<List<ProcessImageResultModel>> SetAllImages(SimplyCosmosCampaign campaign, List<ImageCommand> images, bool updateUrl)
		{
            var mainImage = images?.FirstOrDefault();
            var otherImages = images?.Skip(1).ToList();

            List<ProcessImageResultModel> resultImagesProcessing = new List<ProcessImageResultModel>();
			bool correct;
			if (updateUrl)
			{
				await DeleteCampaignImagesFromBlob(campaign.Images,campaign.Id);
                
                if (mainImage!=null)
                {
                    var resultMainImage = await ProcessMainImage(mainImage, campaign);
                    resultImagesProcessing.Add(new ProcessImageResultModel()
                    {
                        ResultProcess = resultMainImage,
                        ImageId = mainImage.CountryImageId
                    });                    
				}

                var resultsOtherImages = await ProcessOtherImages(campaign, otherImages);
                if (resultsOtherImages?.Any() ?? false)
                    resultImagesProcessing.AddRange(resultsOtherImages);
            }
            else
            {
                if (mainImage != null)
                {
                    correct = UpdateMainImage(mainImage, campaign);
                    if (!correct)
                    {
                        _plasmaLogger.WriteLog(campaign.Id, LogCodes.Warning, errorDescription: "Error processing Main Image");
                        resultImagesProcessing.Add(new ProcessImageResultModel()
                        {
                            ResultProcess = new ImageProcessorResponse()
                            {
                                ErrorDescription = "The main image couldn't be modified"
                            },
                            ImageId = mainImage.CountryImageId
                        });
                    }
                }

                correct = UpdateOtherImages(campaign, otherImages);

                if (!correct)
                {
                    _plasmaLogger.WriteLog(campaign.Id, LogCodes.Warning, errorDescription: "Error processing Other Images");
                    if (otherImages?.Any() ?? false)
                    {
                        foreach (var i in otherImages)
                        {
                            resultImagesProcessing.Add(new ProcessImageResultModel()
                            {
                                ResultProcess = new ImageProcessorResponse()
                                {
                                    ErrorDescription = "The other images couldn't be modified"
                                },
                                ImageId = i.CountryImageId
                            });
                        }
                    }
                }
            }

            return resultImagesProcessing;
		}

		private bool UpdateOtherImages(SimplyCosmosCampaign campaign, List<ImageCommand> otherImages)
		{
            int i = 1;
            string filename = string.Empty;

            if (campaign.VehicleType.ToLower()=="car")
            {
                var listOfImages = campaign.CarOtherImages;
                campaign.CarOtherImages = new List<Image>();
                if (otherImages?.Any() ?? false)
                {
                    foreach (var image in otherImages)
                    {
                        if (image.View == ViewTypeEnum.CustomizedBuyerImage.Description)
                            filename = "customizedbuyerimage";
                        else
                            filename = "otherimages" + i.ToString();
                        var imageCosmos = listOfImages.FirstOrDefault(x => x.UrlCountry == image.UrlCountry && x.CountryImageId == image.CountryImageId);
                        if (imageCosmos == null)
                        {
                            _plasmaLogger.WriteLog(campaign?.Id, LogCodes.Warning, errorDescription: $"the image URL:{ image.UrlCountry} Id:{image.CountryImageId} wasn't found");
                        }
                        else
                        {
                            UpdateImage(imageCosmos, image);
                            campaign.CarOtherImages.Add(imageCosmos);
                        }
                        i++;
                    }
                }
            }
            else if (campaign.VehicleType.ToLower() == "bike")
            {
                var listOfImages = campaign.BikeOtherImages;
                campaign.BikeOtherImages = new List<Image>();
                if (otherImages?.Any() ?? false)
                {
                    foreach (var image in otherImages)
                    {

                        if (image.View == ViewTypeEnum.CustomizedBuyerImage.Description)
                            filename = "customizedbuyerimage";
                        else
                            filename = "otherimages" + i.ToString();

                        var imageCosmos = listOfImages.First(x => x.UrlCountry == image.UrlCountry && x.CountryImageId == image.CountryImageId);
                        UpdateImage(imageCosmos, image);
                        campaign.BikeOtherImages.Add(imageCosmos);                        

                        i++;
                    }
                }
            }

            return true;
        }

		private bool UpdateMainImage(ImageCommand imageModelCreationDTO, SimplyCosmosCampaign campaign)
		{                                 
            if (campaign.VehicleType.ToLower()=="car")
            {
                var image = campaign.CarMainImage.First();
                campaign.CarMainImage = new List<Image>();

                UpdateImage(image, imageModelCreationDTO);
                
                campaign.CarMainImage.Add(image);
            }
            else if (campaign.VehicleType.ToLower() == "bike")
            {
                var image = campaign.BikeMainImage.First();
                campaign.BikeMainImage = new List<Image>();

                UpdateImage(image, imageModelCreationDTO);

                campaign.BikeMainImage.Add(image);
            }

            return true;
        }

        private void UpdateImage(Image image, ImageCommand imageModelCreationDTO)
        {
            image.CountryImageId = imageModelCreationDTO.CountryImageId;
            image.Description = imageModelCreationDTO.Description;
            image.Date = DateTime.Now;
            image.Tags = imageModelCreationDTO.Tags;
            image.View = imageModelCreationDTO.View;
          
            if (!string.IsNullOrEmpty(imageModelCreationDTO.View))
            {
                if(int.TryParse(imageModelCreationDTO.View, out int code))
                {
                    image.ViewId = ViewTypeEnum.New(code).Code;
                }                
            };
                
        }

		/// <summary>
		/// Process Main Image
		/// </summary>
		/// <param name="images"></param>
		/// <param name="campaign"></param>
		/// <returns></returns>
		internal protected virtual async Task<ImageProcessorResponse> ProcessMainImage(ImageCommand images, SimplyCosmosCampaign campaign)
        {
            ImageProcessorResponse result = null;
            Image imageCosmos;
            string filename = "main";
            ImageSQL imageSQL;

            if (campaign.VehicleType.ToLower() == "car")
            {
                campaign.CarMainImage = new List<Image>();
                imageCosmos = _mapper.Map<Image>(images);
                imageSQL = MapImageSQL(imageCosmos);
                result = await ProcessImages(imageCosmos, imageSQL, campaign.Id, filename, campaign.MarketplaceId);      
               
                campaign.CarMainImage.Add(imageCosmos);
            }
            else if (campaign.BikeMainImage ?.Any()??false)
            {
                campaign.BikeMainImage = new List<Image>();
                imageCosmos = _mapper.Map<Image>(images);
                imageSQL = MapImageSQL(imageCosmos);
                result = await ProcessImages(imageCosmos, imageSQL, campaign.Id, filename, campaign.MarketplaceId);               

                campaign.BikeMainImage.Add(imageCosmos);
            }

            return result;
        }

        /// <summary>
        /// Process Images
        /// </summary>
        /// <param name="image"></param>
        /// <param name="imageSQL"></param>
        /// <param name="campaignId"></param>
        /// <param name="filename"></param>
        /// <param name="marketplaceId"></param>
        /// <returns></returns>
        internal protected virtual async Task<ImageProcessorResponse> ProcessImages(Image image, ImageSQL imageSQL, string campaignId, string filename, string marketplaceId)
        {         

            var result = await _imageHelper.ProcessImage(image, _azureStorageConfig, campaignId, filename, marketplaceId);
            var resultProcces = new List<ProcessImageResultModel>();         

            if (result.Uploaded)
            {
                imageSQL.SetCorrectUrlStorage(result.UrlStorage);

                image.StatusImage = ImageStatus.SavedBlobStorage;
                image.UrlStorage = result.UrlStorage;
            }
            else
            {
                imageSQL.SetError();
                image.StatusImage = ImageStatus.ErrorStatus;
                _plasmaLogger.WriteLog(campaignId, LogCodes.CampaignValidation, errorDescription: $"1. Error uploading image {result.ErrorDescription}");
            }
            return result;
        }

        /// <summary>
        /// List all the images of an I18nItems
        /// </summary>
        /// <param name="item"></param>
        /// <returns></returns>
        internal protected virtual List<Image> ListAllImages(ImageModelModificationDTO item)
        {
            List<Image> result = new List<Image>();            

            // Mapping
            try
            {
                if(item.Images.All(x=> x.Index.HasValue))
                {
                    var orderedImages = item.Images.Union(item.OtherImages ?? []).OrderBy(x => x.Index).ToList();
                    var data = _mapper.Map<List<Image>>(orderedImages) ?? [];
					result.AddRange(data);
                }
                else
                {
                    if (item.Images?.Any() ?? false)
                    {
                        result.AddRange(_mapper.Map<List<Image>>(item.Images) ?? []);
                    }
                    if (item.OtherImages?.Any() ?? false)
                    {
                        result.AddRange(_mapper.Map<List<Image>>(item.OtherImages) ?? []);
                    }
                }                
            }
            catch (AutoMapperMappingException ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Automapper : Error mapping Image " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping Image " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            return result;
        }        

        /// <summary>
        /// Put campaign other images
        /// </summary>
        /// <param name="campaign"></param>			
        /// <param name="images"></param>
        internal protected virtual async Task<List<ProcessImageResultModel>> ProcessOtherImages(SimplyCosmosCampaign campaign, List<ImageCommand> images)
        {
            var resultProcces = new List<ProcessImageResultModel>();           

            int i = 1;
            string filename;

            if (campaign.VehicleType.ToLower()=="car")
            {
                campaign.CarOtherImages = new List<Image>();
                if (images?.Any() ?? false)
                {
                    foreach (var image in images)
                    {
                        if (image.View == ViewTypeEnum.CustomizedBuyerImage.Description)
                            filename = "customizedbuyerimage";
                        else
                            filename = "otherimages" + i.ToString();

                        var imageCosmos = _mapper.Map<Image>(image);
                        campaign.CarOtherImages.Add(imageCosmos);

                        var imageSQL = MapImageSQL(imageCosmos);

                        var result = await ProcessImages(imageCosmos, imageSQL, campaign.Id, filename, campaign.MarketplaceId);
                        resultProcces.Add(new ProcessImageResultModel
                        {
                            ResultProcess = result,
                            ImageId = image.CountryImageId
                        });

                        i++;
                    }
                }
            }
            else
            {
                campaign.BikeOtherImages = new List<Image>();
                if (images?.Any() ?? false)
                {
                    foreach (var image in images)
                    {

                        if (image.View == ViewTypeEnum.CustomizedBuyerImage.Description)
                            filename = "customizedbuyerimage";
                        else
                            filename = "otherimages" + i.ToString();

                        var imageCosmos = _mapper.Map<Image>(image);
                        campaign.BikeOtherImages.Add(imageCosmos);

                        var imageSQL = MapImageSQL(imageCosmos);

                        var result = await ProcessImages(imageCosmos, imageSQL, campaign.Id, filename, campaign.MarketplaceId);

                        resultProcces.Add(new ProcessImageResultModel
                        {
                            ResultProcess = result,
                            ImageId = image.CountryImageId
                        });

                        i++;
                    }
                }
            }

            return resultProcces;
        }
        
		/// <summary>
		/// Compare image tags
		/// </summary>
		/// <param name="tags1"></param>
		/// <param name="tags2"></param>
		/// <returns>Returns if the tags are different</returns>
		private bool CompareTags(List<string> tags1, List<string> tags2)
        {
            if(tags1?.Count!=tags2?.Count)
            {
                return true;
            }
            //Compare two List objects for equality, ignoring order
            return !Enumerable.SequenceEqual(tags1.OrderBy(e => e), tags2.OrderBy(e => e));
        }
    }
}

Esta es la clase de test que ya hay:

using Ald.Omega.AmazonGetASIN;
using Ald.Omega.Dispatcher.Application.CampaignImages;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Domain;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using ALD.RepositoryBaseCosmosDB.Settings;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using ImageProcessor.Models;
using MarketplaceCommunicator;
using MarketplaceCommunicator.Helpers;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Models.Campaign.Creation;
using Omega.Business.Models.Campaign.Modification;
using Plasma2API.Services.Tests.Factories;
using RepositoryCosmosDB.Models;
using ServicesSQLServer.CampaignUnitOfWork;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Xunit;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCustomFluentValidator;
using Infrastructure;
using AutoFixture;
using DocumentFormat.OpenXml.Office2010.ExcelAc;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Microsoft.AspNetCore.Mvc;
using static Ald.Omega.Dispatcher.Application.Interfaces.ICampaignImagesService;
using Ald.Omega.Dispatcher.Application.Interfaces;
using static Ald.Omega.Dispatcher.Domain.SimplyCampaignSQL;

namespace Plasma2API.Services.Tests
{
	[ExcludeFromCodeCoverage]
	public class CampaignImagesServiceTest_L0
	{

		private Mock<CampaignImagesService> _campaignImagesService = null;

		private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
		private readonly Mock<IOwnerRepository> _ownerRepository;
		private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
		private readonly Mock<IPlasmaLogger> _plasmaLogger;
		private readonly Mock<IMapper> _mapper;
		private readonly Mock<ICampaignGroupRepository> _campaignGroupRepository;
		private readonly Mock<ICountryRepository> _countryRepository;
		private readonly Mock<IHttpClientFactory> _httpClientFactory;
		private readonly IOptions<Infrastructure.ServiceSettings> _serviceSettings;
		private readonly Mock<ICampaignUnitOfWork> _campaignUnitOfWork;
		private readonly Mock<ICampaignGroupCountryDelegationRepository> _campaignGroupCountryDelegationRepository;
		private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Mock<IValidator<ImageUpdateCommand>> _imagesUpdateValidator;
        private readonly Mock<IImageHelper> _imageHelper;
		private readonly Mock<IOptions<AzureStorageConfig>> _azureStorageConfig;
		private readonly Mock<IOptionsSnapshot<CosmosConnectionSettings>> _settings;
		private readonly Mock<AmazonGetASIN> _amazonGetASIN;		
		private readonly Mock<ICampaignValidationService> _campaignValidationService;
		private Fixture _fixture;

		/// <summary>
		/// Default constructor
		/// </summary>
		public CampaignImagesServiceTest_L0()
		{
			_campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
			_ownerRepository = new Mock<IOwnerRepository>();
			_countryDelegationRepository = new Mock<ICountryDelegationRepository>();
			_mapper = new Mock<IMapper>();
			_fixture = new Fixture();
			_fixture.Inject<int>(1);
			_fixture.Inject<string>("-");
			_fixture.Inject<bool?>(null);
			_campaignGroupRepository = new Mock<ICampaignGroupRepository>();
			_countryRepository = new Mock<ICountryRepository>();
			_httpClientFactory = new Mock<IHttpClientFactory>();
			_campaignUnitOfWork = new Mock<ICampaignUnitOfWork>();
			_campaignGroupCountryDelegationRepository = new Mock<ICampaignGroupCountryDelegationRepository>();			
			_campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>();
			_campaignValidationService = new Mock<ICampaignValidationService>();
			_imagesUpdateValidator = new Mock<IValidator<ImageUpdateCommand>>();

			_imageHelper = new Mock<IImageHelper>();
			_imageHelper.Setup(p => p.GetCampaignImages(It.IsAny<Campaign>())).Returns(CampaignImagesFactory.GetImageList());

			_azureStorageConfig = new Mock<IOptions<AzureStorageConfig>>();
			_settings = new Mock<IOptionsSnapshot<CosmosConnectionSettings>>();
			_serviceSettings = Options.Create(new Infrastructure.ServiceSettings() { });

			_campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();

			_plasmaLogger = new Mock<IPlasmaLogger>();
			_plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));

			_amazonGetASIN = new Mock<AmazonGetASIN>();

			_campaignImagesService = CreateDefaultCampaignImagesService();

		}

		private Mock<CampaignImagesService> CreateDefaultCampaignImagesService()
		{
			Mock<IBatchServiceBusSender> _batchServiceBusSender = new Mock<IBatchServiceBusSender>();
			Mock<IBatchRepository> _batchRepository = new Mock<IBatchRepository>();
			var campaignServiceBase = new Mock<CampaignImagesService>(
				_plasmaLogger.Object,
				_mapper.Object,
				_imageHelper.Object,
				_azureStorageConfig.Object,
				_httpClientFactory.Object,
				_campaignCosmosDBServices.Object,
				_campaignRepository.Object,
				_imagesUpdateValidator.Object,
				 Options.Create(new ServiceSettings() { SendServiceBusMessage = false }))
			{
				CallBase = true
			};

			return campaignServiceBase;
		}

		private void CreateDefaultServiceMockedBase(bool IsCheckImagesUpdated = false, bool IsPutImages = false, bool IsPutOtherImages = false, bool IsValidateImages = false, bool IsProcessMainImage = false, bool IsProcessImages = false)
		{			
			if (IsCheckImagesUpdated)
			{
				_campaignImagesService.Setup(p => p.GetStrinBase64Attach(It.IsAny<Stream>())).Returns(It.IsAny<string>());
			};

			Campaign campaignToModify = new Campaign()
			{
				I18NItems = new List<I18nItems>()
				{
					new I18nItems()
					{
						Car = new Car()
						{
							Images = new List<Image>()
							{
								new Image(){ UrlCountry ="-"}
							},
							OtherImages= new List<Image>()
							{
								new Image(){ UrlCountry ="-"}
							}
						}
					}
				}
			};

			//_campaignCosmosDBServices.Setup(x => x.GetCampaignByIdAsync("123")).ReturnsAsync(campaign);
			if (IsPutImages)
			{
				//_campaignImagesService.Setup(p => p.GetListImages(It.IsAny<Campaign>())).Returns(It.IsAny<List<Image>>());
				_campaignImagesService.Setup(p => p.ProcessMainImage(It.IsAny<ImageCommand>(), It.IsAny<SimplyCosmosCampaign>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = true });
				_campaignImagesService.Setup(p => p.ProcessOtherImages(It.IsAny<SimplyCosmosCampaign>(), It.IsAny<List<ImageCommand>>())).ReturnsAsync(new List<ProcessImageResultModel>() { new ProcessImageResultModel() { ResultProcess = new ImageProcessorResponse() { Uploaded = true } } });
				_campaignImagesService.Setup(p => p.FillAllImagesInCampaignSQL(It.IsAny<SimplyCosmosCampaign>(), It.IsAny<SimplyCampaignSQL>()));

				_campaignCosmosDBServices.Setup(x => x.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(campaignToModify);

				_campaignCosmosDBServices.Setup(x => x.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(new Campaign());

				_campaignRepository.Setup(x => x.GetByOmegaId(It.IsAny<string>(), true, false, false, false, true, true)).Returns(new CampaignSQL());
				_campaignRepository.Setup(x => x.UpdateImagesWithRequest(It.IsAny<SimplyCampaignSQL>(), It.IsAny<bool>(), It.IsAny<int>()));

				_imageHelper.Setup(x => x.ProcessImage(It.IsAny<Image>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = true, UrlStorage = "http://urlstoarge.com/main" });
				_imageHelper.Setup(x => x.DeleteImagesFromBlob(It.IsAny<List<Image>>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>())).ReturnsAsync(It.IsAny<bool>());				
			}

			if (IsPutOtherImages)
			{
				_mapper.Setup(x => x.Map<Image>(It.IsAny<ImageModelCreationDTO>())).Returns(new Image() { UrlCountry = "-" });
				_mapper.Setup(x => x.Map<Image>(It.IsAny<ImageCommand>())).Returns(new Image() { UrlCountry = "-" });
				_campaignImagesService.Setup(p => p.ProcessImages(It.IsAny<Image>(), It.IsAny<ImageSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync((new ImageProcessorResponse() { Uploaded = true }));
				_campaignImagesService.Setup(p => p.MapImageSQL(It.IsAny<Image>())).Returns(new ImageSQL("", "","-", Infrastructure.InfrastructureConstants.ImageStatus.Created, 2));
			}

			if (IsValidateImages)
			{
				_campaignImagesService.Setup(p => p.ListAllImages(It.IsAny<ImageModelModificationDTO>())).Returns(new List<Image>() { new Image() });
			}

			if (IsProcessMainImage)
			{
				_campaignImagesService.Setup(p => p.ProcessImages(It.IsAny<Image>(), It.IsAny<ImageSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = true });
				_mapper.Setup(x => x.Map<Image>(It.IsAny<ImageModelCreationDTO>())).Returns(new Image() { UrlCountry = "-" });
				_mapper.Setup(x => x.Map<Image>(It.IsAny<ImageCommand>())).Returns(new Image() { UrlCountry = "-" });
			}

			if (IsProcessImages)
			{
				_imageHelper.Setup(p => p.ProcessImage(It.IsAny<Image>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = true, UrlStorage = "http://urlstoarge.com/main", ErrorDescription = null });
			}			
		}


		[Fact]
		public void GetStrinBase64Attach_WithStream_ShouldReturnBase64String()
		{
			//Arrange	
			byte[] bytes = Encoding.ASCII.GetBytes("Get the content of an attached file as a base64 string");
			Stream stream = new MemoryStream(bytes);
			CreateDefaultServiceMockedBase();

			//Act			
			var result = _campaignImagesService.Object.GetStrinBase64Attach(stream);

			//Assert			
			result.Should().Be(Convert.ToBase64String(bytes, 0, bytes.Length));
		}

		[Fact]
		public void FillAllImages_WithCampaings_ShouldReturnVoid()
		{
			//Arrange		
			SimplyCampaignSQL campaignSQL = _fixture.Create<SimplyCampaignSQL>() with
			{ 
				Images = new List<ImageSQL>() 
				{ 
				new ImageSQL("-", Guid.NewGuid().ToString(), urlCountry:"http://www.es.es", Infrastructure.InfrastructureConstants.ImageStatus.Created, null, null) 
				}				
			};
			CreateDefaultServiceMockedBase(IsPutOtherImages:true);

			//Act			
			Action result = () => _campaignImagesService.Object.FillAllImagesInCampaignSQL(CampaignImagesFactory.GetCampaignImageList(), campaignSQL);

			//Assert			
			result.Should().NotThrow<Exception>();
		}

		[Fact]
		public async Task GetProcessingImagesCampaigns_WithCorrectParameters_ShouldReturnIntList()
		{
			//Arrange		
			DateTime dateToCompare = DateTime.Now;
			int periodicity = 1;
			List<int> intList = new List<int>() { 32, 7, 98 };

			_campaignRepository.Setup(x => x.GetProcessingImagesCampaigns(It.IsAny<DateTime>(), It.IsAny<int>())).ReturnsAsync(intList);
			CreateDefaultServiceMockedBase();

			//Act			
			var result = await _campaignImagesService.Object.GetProcessingImagesCampaigns(dateToCompare, periodicity);

			//Assert			
			result.Should().BeOfType(typeof(List<int>));
		}

		[Fact]
		public void GetProcessingImagesCampaigns_WithGetProcessingImagesCampaignsException_ShouldReturnException()
		{
			//Arrange		
			DateTime dateToCompare = DateTime.Now;
			int periodicity = 1;

			_campaignRepository.Setup(x => x.GetProcessingImagesCampaigns(It.IsAny<DateTime>(), It.IsAny<int>())).Throws<Exception>();
			CreateDefaultServiceMockedBase();

			//Act			
			Func<Task> result = async () => await _campaignImagesService.Object.GetProcessingImagesCampaigns(dateToCompare, periodicity);

			//Assert			
			result.Should().ThrowAsync<Exception>();
		}


		[Fact]
		public async Task GetProcessingImagesCampaigns_WithCampaignsIdsIsNull_ShouldReturnNull()
		{
			//Arrange			      			
			List<int> IntNullList = null;
			DateTime dateToCompare = DateTime.Now;
			int periodicity = 1;

			_campaignRepository.Setup(x => x.GetProcessingImagesCampaigns(It.IsAny<DateTime>(), It.IsAny<int>())).ReturnsAsync(IntNullList);

			CreateDefaultServiceMockedBase();

			//Act			
			var result = await _campaignImagesService.Object.GetProcessingImagesCampaigns(dateToCompare, periodicity);

			//Assert			
			result.Should().BeNull();
		}

		[Fact]
		public async Task PutImages_WithCorrectParameters_ShouldReturnImageModelModificationDTO()
		{
			//Arrange
			var campaign = new SimplyCosmosCampaign() { Id = "222", CountryDelegationId = "1", CarMainImage = new List<Image>() { new Image()}, CarOtherImages = new List<Image>() { new Image() }, VehicleType = VehicleType.Car.ToString() };
			var campaignSQL = new Fixture().Create<SimplyCampaignSQL>();

			CreateDefaultServiceMockedBase(IsPutImages: true);

			var imagesCommands = _fixture.CreateMany<ImageCommand>(2);
			var imagesUpdateCommand = new ImageUpdateCommand(imagesCommands.Take(1).ToList(), imagesCommands.Skip(1).ToList(), campaignSQL, campaign);

			//Act
			var result = await _campaignImagesService.Object.PutImages(imagesUpdateCommand, false);

			//Assert
			result.Item1.Should().BeOfType(typeof(List<ImageCommand>));
		}

		[Fact]
		public void PutImages_WithNullParams_ShouldReturnException()
		{
			CreateDefaultServiceMockedBase(IsPutImages: true);
			

			//Arrange
			SimplyCosmosCampaign campaign = null;
			var campaignSQL = new Fixture().Create<SimplyCampaignSQL>();
			var imagesCommands = _fixture.CreateMany<ImageCommand>(2);

			var imagesUpdateCommand = new ImageUpdateCommand(imagesCommands.Take(1).ToList(), imagesCommands.Skip(1).ToList(),campaignSQL, campaign);

			//Act
			Func<Task> act = async () => await _campaignImagesService.Object.PutImages(imagesUpdateCommand, false);

			//Assert
			act.Should().ThrowAsync<Exception>();


			//Arrange
			campaign = new SimplyCosmosCampaign();
			campaignSQL = null;
			imagesUpdateCommand = new ImageUpdateCommand(imagesCommands.Take(1).ToList(), imagesCommands.Skip(1).ToList(),  campaignSQL, campaign);

			//Act
			act = async () => await _campaignImagesService.Object.PutImages(imagesUpdateCommand, false);

			//Assert
			act.Should().ThrowAsync<Exception>();


			//Arrange
			campaign = new SimplyCosmosCampaign();
			campaignSQL = _fixture.Create<SimplyCampaignSQL>();

			imagesUpdateCommand = new ImageUpdateCommand(null, null, campaignSQL, campaign);

			//Act
			act = async () => await _campaignImagesService.Object.PutImages(imagesUpdateCommand, false);

			//Assert
			act.Should().ThrowAsync<Exception>();
		}

		[Fact]
		public async Task PutOtherImages_WithCorrectParameters_ShouldReturnTrue()
		{
			//Arrange			
			CreateDefaultServiceMockedBase(IsPutOtherImages: true);
			var imagesCommands = _fixture.CreateMany<ImageCommand>(2);

			//Act
			var result = await _campaignImagesService.Object.ProcessOtherImages(CampaignImagesFactory.GetCampaignImageList(), CampaignImagesFactory.GetValidImageCommandList());

			//Assert
			result.All(p=>p.ResultProcess.Uploaded).Should().BeTrue();


			//Arrange			
			var campaignBike = CampaignImagesFactory.GetCampaignWithBikeImageList();

			//Act
			result = await _campaignImagesService.Object.ProcessOtherImages(campaignBike, CampaignImagesFactory.GetValidImageCommandList());

			//Assert
			result.All(p => p.ResultProcess.Uploaded).Should().BeTrue();
		}

		[Fact]
		public async Task ProcessMainImage_WithCarImages_ShouldReturnTrue()
		{
			//Arrange					
			CreateDefaultServiceMockedBase(IsProcessMainImage: true);

			//Act						
			var result = await _campaignImagesService.Object.ProcessMainImage(CampaignImagesFactory.GetValidImageCommandList().FirstOrDefault(), CampaignImagesFactory.GetCampaignImageList());

			//Assert			
			result.Uploaded.Should().BeTrue();
		}

		[Fact]
		public async Task ProcessMainImage_WithCarImagesUploadedFalse_ShouldReturnFalse()
		{
			//Arrange					
			CreateDefaultServiceMockedBase(IsProcessMainImage: true);
			_campaignImagesService.Setup(p => p.ProcessImages(It.IsAny<Image>(), It.IsAny<ImageSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = false });

			//Act						
			var result = await _campaignImagesService.Object.ProcessMainImage(CampaignImagesFactory.GetValidImageCommandList().FirstOrDefault(), CampaignImagesFactory.GetCampaignImageList());

			//Assert			
			result.Uploaded.Should().BeFalse();
		}

		[Fact]
		public async Task ProcessMainImage_WithBikeImages_ShouldReturnTrue()
		{
			//Arrange					
			CreateDefaultServiceMockedBase(IsProcessMainImage: true);

			//Act						
			var result = await _campaignImagesService.Object.ProcessMainImage(CampaignImagesFactory.GetValidImageCommandList().FirstOrDefault(), CampaignImagesFactory.GetBikeCampaignImageList());

			//Assert			
			result.Uploaded.Should().BeTrue();
		}

		[Fact]
		public async Task ProcessMainImage_WithBikeImagesUploadedFalse_ShouldReturnFalse()
		{
			//Arrange					
			CreateDefaultServiceMockedBase(IsProcessMainImage: true);

			_campaignImagesService.Setup(p => p.ProcessImages(It.IsAny<Image>(), It.IsAny<ImageSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = false });

			//Act						
			var result = await _campaignImagesService.Object.ProcessMainImage(CampaignImagesFactory.GetValidImageCommandList().FirstOrDefault(), CampaignImagesFactory.GetBikeCampaignImageList());

			//Assert			
			result.Uploaded.Should().BeFalse();
		}

		[Fact]
		public async Task ProcessImages_WithImages_ShouldReturnTrue()
		{
			//Arrange					
			CreateDefaultServiceMockedBase(IsProcessImages: true);

			//Act						
			var result = await _campaignImagesService.Object.ProcessImages(CampaignImagesFactory.GetImage(), CampaignImagesFactory.GetImageSQL(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>());

			//Assert			
			result.Uploaded.Should().BeTrue();
		}

		[Fact]
		public async Task ProcessImages_WithResultUploadedFalse_ShouldReturnFalse()
		{
			//Arrange					
			CreateDefaultServiceMockedBase();
			_imageHelper.Setup(p => p.ProcessImage(It.IsAny<Image>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new ImageProcessorResponse() { Uploaded = false, UrlStorage = "http://urlstoarge.com/main", ErrorDescription = "Error uploading image" });

			//Act						
			var result = await _campaignImagesService.Object.ProcessImages(CampaignImagesFactory.GetImage(), CampaignImagesFactory.GetImageSQL(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>());

			//Assert			
			result.Uploaded.Should().BeFalse();
		}
		

		[Fact]
		public void ListAllImages_WithImage_ShouldReturnImageList()
		{
			//Arrange					
			CreateDefaultServiceMockedBase();			
			_mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(CampaignImagesFactory.GetCorrectImageList());

			//Act						
			var result = _campaignImagesService.Object.ListAllImages(CampaignImagesFactory.GetImageModelModificationDTO());

			//Assert			
			result.Should().HaveCount(CampaignImagesFactory.GetImageModelModificationDTO().Images.Count + CampaignImagesFactory.GetImageModelModificationDTO().OtherImages.Count, "Get a list of images");
		}


		[Fact]
		public void ListAllImages_WithMapException_ShouldReturnException()
		{
			//Arrange					
			CreateDefaultServiceMockedBase();
			_mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Throws<AutoMapperMappingException>();

			//Act						
			Action result = ()=> _campaignImagesService.Object.ListAllImages(CampaignImagesFactory.GetImageModelModificationDTO());

			//Assert			
			result.Should().Throw<AutoMapperMappingException>();

			//Arrange								
			_mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Throws<Exception>();

			//Act						
			result = () => _campaignImagesService.Object.ListAllImages(CampaignImagesFactory.GetImageModelModificationDTO());

			//Assert			
			result.Should().Throw<Exception>();
		}

		[Fact]
		public void ImagesModified_WithEqualData_ShouldWork()
		{
			//ARRANGE
			ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Tags = new List<string> { "tag1", "tag2" }, View = "front" } } };
			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Tags = new List<string> { "tag1", "tag2" }, View = "front" } } };
			
			//CreateDefaultServiceMockedBase(IsValidateImages: true);
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Tags = new List<string> { "tag1", "tag2" }, View = "front" } });
	

			//ACT
			var (updatedUrl,modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			updatedUrl.Should().BeFalse();
		}

		[Fact]
		public void ImagesModified_WithDifferentCountryImageId_ShouldReturnModifiedTrue()
		{
			//ARRANGE
			ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1235", UrlCountry = "http:\\urlimage.jpg" } } };

			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage =  new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg" } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1235", UrlCountry = "http:\\urlimage.jpg" } });
			//ACT
			var (updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeTrue();
		}
		[Fact]
		public void ImagesModified_WithDifferentDescription_ShouldReturnModifiedTrue()
		{
			//ARRANGE
			ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Description="Des1" , Tags = new List<string>() } } };

			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Description = "Des2" , Tags = new List<string>() } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Description = "Des1", Tags = new List<string>() } });
			_mapper.Setup(x => x.Map<List<Image>>(images.OtherImages)).Returns(new List<Image>());
			//ACT
			var (updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images,1,campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeFalse();
		}
		[Fact]
		public void ImagesModified_WithDifferentViewType_ShouldReturnModifiedTrue()
		{
			//ARRANGE
			ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View="top" , Tags = new List<string>() } } };
			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "bottom", Tags = new List<string>() } } };

			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "top", Tags = new List<string>() } });
			_mapper.Setup(x => x.Map<List<Image>>(images.OtherImages)).Returns(new List<Image>());
			//ACT
			var (updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images,1,campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeFalse();
		}
		[Fact]
		public void ImagesModified_WithDifferentUrl_ShouldReturnModifiedAndUpdatedUrlTrue()
		{
			//ARRANGE
			ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "top" } } };
			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top" } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage1.jpg", View = "top" } });
			//ACT
			var (updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeTrue();
		}
		[Fact]
		public void ImagesModified_WithDifferentTags_ShouldReturnModifiedTrue()
		{
			//ARRANGE
			ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "top", Tags = null } } };
			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = new List<string>() { "tag1" } } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = null } });
			//ACT
			var (updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeFalse();



			//ARRANGE
			images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "top", Tags = new List<string>() { "tag1" } } } };
			campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = null } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = new List<string>() { "tag1" } } });
			//ACT
			(updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeFalse();


			//ARRANGE
			images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "top", Tags = new List<string>() { "tag1" } } } };
			campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = new List<string>() { "tag2" } } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = new List<string>() { "tag1" } } });
			//ACT
			(updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updatedUrl.Should().BeFalse();


			//ARRANGE
			images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", View = "top", Tags = new List<string>() { "tag1", "tag2" } } } };
			campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = new List<string>() { "tag2", "tag1" } } } };
			_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage2.jpg", View = "top", Tags = new List<string>() {  "tag1","tag2" } } });
			//ACT
			(updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeFalse();
			updatedUrl.Should().BeFalse();
		}

		[Fact]
		public void ImagesModified_WithMoreImages_ShouldWork()
		{
            //ARRANGE
            ImageModelModificationDTO images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg" }, new ImageModelCreationDTO() { CountryImageId = "1235", UrlCountry = "http:\\urlimage.jpg" } } };
            SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg" } } };
            _mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg" }, new  Image() { CountryImageId = "1235", UrlCountry = "http:\\urlimage.jpg" } });
            _mapper.Setup(x => x.Map<List<Image>>(images.OtherImages)).Returns(new List<Image>());

            //ACT
            var (updatedUrl, modified) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
		}

		[Fact]
		public void ImagesModified_WithNullData_ShouldThrowException()
		{
			//ARRANGE
			ImageModelModificationDTO images = null;
			_mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() }, new Image() { CountryImageId = "2", UrlCountry = "http:\\urlimage2.jpg", Tags = new List<string>(), Description = "new description" }, new Image() { CountryImageId = "3", UrlCountry = "http:\\urlimage3.jpg", Tags = new List<string>() } });

			//ACT
			Action result = () => _campaignImagesService.Object.ImagesModified(images:null, 2, null);

			//ASSERT
			result.Should().Throw<ArgumentNullException>();

			//ARRANGE
			images = new ImageModelModificationDTO()
			{
				Images = new Fixture().CreateMany<ImageModelCreationDTO>(2).ToList()
			};

			//ACT
			result = () => _campaignImagesService.Object.ImagesModified(images, 2, null);			

			//ASSERT
			result.Should().NotThrow<ArgumentNullException>("Because in the customization could not be old images");
		}


		[Fact]
		public void ImagesModified_WithImagesInDifferentOrder_ShouldWork()
		{
			//ARRANGE
			var images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Index = 0 } }, OtherImages = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Index = 2 }, new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Index = 1 } } };
			SimplyCosmosCampaign campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() } }, CarOtherImages = new List<Image>() { new Image() { CountryImageId = "2", UrlCountry = "http:\\urlimage2.jpg", Tags = new List<string>() }, new Image() { CountryImageId = "3", UrlCountry = "http:\\urlimage3.jpg", Tags = new List<string>() } } };
			//_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() } });
			_mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() }, new Image() { CountryImageId = "3", UrlCountry = "http:\\urlimage3.jpg", Tags = new List<string>() }, new Image() { CountryImageId = "2", UrlCountry = "http:\\urlimage2.jpg", Tags = new List<string>() } });

			//ACT
			var (modified, updated) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			modified.Should().BeTrue();
			updated.Should().BeTrue();

			//ARRANGE
			images = new ImageModelModificationDTO() { Images = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Index = 0 } }, OtherImages = new List<ImageModelCreationDTO>() { new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Index = 2 }, new ImageModelCreationDTO() { CountryImageId = "1234", UrlCountry = "http:\\urlimage.jpg", Index = 1 } } };
			campaign = new SimplyCosmosCampaign() { CarMainImage = new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() } }, CarOtherImages = new List<Image>() { new Image() { CountryImageId = "2", UrlCountry = "http:\\urlimage2.jpg", Tags = new List<string>(), Description = "original description" }, new Image() { CountryImageId = "3", UrlCountry = "http:\\urlimage3.jpg", Tags = new List<string>() } } };
			//_mapper.Setup(x => x.Map<List<Image>>(images.Images)).Returns(new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() } });
			_mapper.Setup(x => x.Map<List<Image>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(new List<Image>() { new Image() { CountryImageId = "1", UrlCountry = "http:\\urlimage1.jpg", Tags = new List<string>() }, new Image() { CountryImageId = "2", UrlCountry = "http:\\urlimage2.jpg", Tags = new List<string>(), Description = "new description" }, new Image() { CountryImageId = "3", UrlCountry = "http:\\urlimage3.jpg", Tags = new List<string>() } });

			//ACT
			(modified, updated) = _campaignImagesService.Object.ImagesModified(images, 1, campaign.Images);

			//ASSERT
			updated.Should().BeTrue();
		}


		[Fact]
		public async Task PutImagesValidation_WithValidatePutImagesWithErrors_ShouldReturnFailure()
		{
			//ARRANGE
			var validationResult = new Dictionary<string, List<string>>()
			{
				{ "error", new List<string>() {"Some error"} }
			};
			ImageModelModificationDTO images = _fixture.Create<ImageModelModificationDTO>();
			_campaignImagesService.Setup(p => p.ValidatePutImages(It.IsAny<ImageUpdateCommand>())).ReturnsAsync(validationResult);			

			//ACT
			(PutImagesResult result, Dictionary<string, List<string>> validation, ImageUpdateCommand command) = await _campaignImagesService.Object.PutImagesValidation(_fixture.Create<string>(),
				images,
				GetPublishedCampaignSQL(),
				_fixture.Create<SimplyCosmosCampaign>(),
				_fixture.Create<string>(),
				_fixture.Create<bool>());

			//ASSERT
			result.Should().Be(PutImagesResult.Failure);
		}
		[Fact]
		public async Task PutImagesValidation_WithNoForceUpdateNoModified_ShouldUseImagesModified()
		{
			//ARRANGE
			bool updatedUrl = false;
			bool modified = false;
			ImageModelModificationDTO images = _fixture.Create<ImageModelModificationDTO>();
			_campaignImagesService.Setup(p => p.ValidatePutImages(It.IsAny<ImageUpdateCommand>())).ReturnsAsync((Dictionary<string, List<string>>)null);
			_campaignImagesService.Setup(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<List<Image>>())).Returns((updatedUrl, modified));

			//ACT
			(PutImagesResult result, Dictionary<string, List<string>> validation, ImageUpdateCommand command) = await _campaignImagesService.Object.PutImagesValidation(_fixture.Create<string>(),
				images,
				GetPublishedCampaignSQL(),
				_fixture.Create<SimplyCosmosCampaign>(),
				_fixture.Create<string>(),
				forceUpdate: false);

			//ASSERT
			_campaignImagesService.Verify(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<List<Image>>()), Times.Once, "Is called because no forceUpdate is set to true");
			result.Should().Be(PutImagesResult.NotModified, "Not modified, return not modified");

		}

		[Fact]
		public async Task PutImagesValidation_WithNoForceUpdateNotUrlModified_ShouldUseImagesModified()
		{
			//ARRANGE
			ImageModelModificationDTO images = _fixture.Create<ImageModelModificationDTO>();
			_campaignImagesService.Setup(p => p.ValidatePutImages(It.IsAny<ImageUpdateCommand>())).ReturnsAsync((Dictionary<string, List<string>>)null);			
			
			var updatedUrl = false;
			var modified = true;
			_campaignImagesService.Setup(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<List<Image>>())).Returns((updatedUrl, modified));
			//ACT
			(PutImagesResult result, Dictionary<string, List<string>> validation, ImageUpdateCommand command) = await _campaignImagesService.Object.PutImagesValidation(_fixture.Create<string>(),
				images,
				GetPublishedCampaignSQL(),
				_fixture.Create<SimplyCosmosCampaign>(),
				_fixture.Create<string>(),
				forceUpdate: false);

			//ASSERT
			_campaignImagesService.Verify(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<List<Image>>()), Times.Once, "Is called because no forceUpdate is set to true");
			result.Should().Be(PutImagesResult.ModifiedWithoutUrl, "Not modified, return not modified");

		}


		[Fact]
		public async Task PutImagesValidation_WithNoForceUpdateUpdatedUrl_ShouldUseImagesModified()
		{
			//ARRANGE		
			ImageModelModificationDTO images = _fixture.Create<ImageModelModificationDTO>();
			_campaignImagesService.Setup(p => p.ValidatePutImages(It.IsAny<ImageUpdateCommand>())).ReturnsAsync((Dictionary<string, List<string>>)null);				
			bool updatedUrl = true;
			bool modified = true;
			_campaignImagesService.Setup(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<List<Image>>())).Returns((updatedUrl, modified));
			//ACT
			(PutImagesResult result, Dictionary<string, List<string>> validation, ImageUpdateCommand command) = await _campaignImagesService.Object.PutImagesValidation(_fixture.Create<string>(),
				images,
				GetPublishedCampaignSQL(),
				_fixture.Create<SimplyCosmosCampaign>(),
				_fixture.Create<string>(),
				forceUpdate: false);

			//ASSERT
			_campaignImagesService.Verify(p => p.ImagesModified(It.IsAny<ImageModelModificationDTO>(), It.IsAny<int>(), It.IsAny<List<Image>>()), Times.Once, "Is called because no forceUpdate is set to true");
			result.Should().Be(PutImagesResult.ModifiedWithUrl, "Not modified, return not modified");
		}

		private SimplyCampaignSQL GetPublishedCampaignSQL()
		{
			var cgcd = _fixture.Build<SimplyCampaignGroupCountryDelegation>().With(p => p.PublicationStatus, "Published").Create();
			_fixture.Inject(cgcd);
			var campaignSQL = _fixture.Build<SimplyCampaignSQL>().With(p => p.ValidationStatus, "Created").Create();
			return campaignSQL;
		}

		[Fact]
		public async Task PutImagesValidation_WithForceUpdate_ShouldReturnModifiedUrl()
		{
			//ARRANGE
			ImageModelModificationDTO images = _fixture.Create<ImageModelModificationDTO>(); 
			_campaignImagesService.Setup(p => p.ValidatePutImages(It.IsAny<ImageUpdateCommand>())).ReturnsAsync((Dictionary<string, List<string>>)null);

			//ACT
			(PutImagesResult result, Dictionary<string, List<string>> validation, ImageUpdateCommand command) = await _campaignImagesService.Object.PutImagesValidation(_fixture.Create<string>(),
				images,
				_fixture.Create<SimplyCampaignSQL>(),
				_fixture.Create<SimplyCosmosCampaign>(),
				_fixture.Create<string>(),
				forceUpdate:true);

			//ASSERT
			result.Should().Be(PutImagesResult.ModifiedWithUrl);
			
		}
	}

}

Y estos son los métodos que me piden cubrir:
ValidatePutImages
FillAllImagesInFullCampaignSQL
FillAllImagesData
ListAllImages
MapImageSQL
MapImageData
DeleteCampaignImagesFromBlob
SetAllImages
UpdateOtherImages (bike case)