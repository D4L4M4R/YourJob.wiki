Ahora tengo que cubrir esta clase:


using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using ImageProcessor.Models;
using Infrastructure;
using MarketplaceCommunicator.Helpers;
using MarketplaceCommunicator.Interfaces;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using Omega.Business.Enums;

namespace MarketplaceCommunicator
{
    /// <summary>
    /// Process images
    /// </summary>
	public class ProcessImages : MarketplaceCommunicator, IProcessImages
	{
		/// <summary>
		/// Campaign CosmosDB Services
		/// </summary>
		private readonly ICampaignCosmosDBServices _campaignCosmosServices;
		private readonly RepositorySQLServer.Repositories.ICampaignRepository _campaignRepository;
		internal IEnumerable<CampaignImagesData> campaignsImagesData;
		internal List<Campaign> cosmosCampaigns;
		private readonly AzureStorageConfig _azureStorageConfig;
		private readonly IImageHelper _imageHelper;
		private readonly IProcessResultCampaign _processResultCampaign;
		private readonly IServiceBusMessageRepository _serviceBusMessageRepository;
		private readonly IBatchRepository _batchRepository;
		/// <summary>
		/// Image Repository
		/// </summary>
		private readonly IImageRepository _imageRepository;
		private readonly IBatchServiceBusSender _batchServiceBusSender;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="campaignCosmoServices"></param>
        /// <param name="campaignRepository"></param>
        /// <param name="imageRepository"></param>
        /// <param name="azureStorageConfig"></param>
        /// <param name="imageHelper"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="processResultCampaign"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="batchRepository"></param>
        /// <param name="batchServiceBusSender"></param>
        public ProcessImages(ICampaignCosmosDBServices campaignCosmoServices, RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, IImageRepository imageRepository, 
							IOptions<AzureStorageConfig> azureStorageConfig, IImageHelper imageHelper,
							ICountryDelegationRepository countryDelegationRepository, IPlasmaLogger plasmaLogger, IOptions<ServiceSettings> serviceSettings, 
							IProcessResultCampaign processResultCampaign, IServiceBusMessageRepository serviceBusMessageRepository, IBatchRepository batchRepository, IBatchServiceBusSender batchServiceBusSender) 
			: base(countryDelegationRepository, plasmaLogger, serviceSettings)
		{
			_campaignRepository = campaignRepository;
			_campaignCosmosServices = campaignCosmoServices;
			_imageRepository = imageRepository;
			_azureStorageConfig = azureStorageConfig.Value;
			_imageHelper = imageHelper;
			_processResultCampaign = processResultCampaign;
			_serviceBusMessageRepository = serviceBusMessageRepository;
			_batchRepository = batchRepository;
			_batchServiceBusSender = batchServiceBusSender;
		}		

		/// <summary>
		/// Internal call from the base class
		/// </summary>
		protected  internal override void SetComponentSettings()
		{
			campaignStatusToControl = CampaignStatus.PendingProcessImages;
		}

        /// <summary>
        /// Execute the operation
        /// </summary>
        /// <returns></returns>
        public override async Task<bool> Run()
        {
            try
            {
                return await base.Run();
            }
            catch (Exception ex)
            {
				_plasmaLogger.WriteLog(null, LogCodes.Error, errorDescription: "Error processing Images", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				return false;
            }            
        }
        /// <summary>
        /// Create a list of campaigns grouped by marketplace delegation
        /// </summary>
        protected internal override async Task ReadInformation()
		{
			cosmosCampaigns = new List<Campaign>();

			try
            {
				campaignsImagesData = _campaignRepository.GetByStatusImages(campaignStatusToControl.ToString());
			}
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(null, LogCodes.Error, errorDescription: $"Error getting campaigns to process images from SQL: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

			if ((campaignsImagesData != null) && (campaignsImagesData?.Count() > 0))
			{
				var omegaIdsSQL = campaignsImagesData.Select(x => x.OmegaId).ToList();

				try
				{
					cosmosCampaigns = await _campaignCosmosServices.GetCampaignsListByIds(omegaIdsSQL);
				}
				catch (Exception ex)
				{
					_plasmaLogger.WriteLog(null, LogCodes.Error, errorDescription: $"Error getting campaigns to process images from Cosmos: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					throw;
				}

				if (campaignsImagesData.ToList()?.Count != cosmosCampaigns?.Count)
				{
					var parentSKUs = cosmosCampaigns.Select(x => x.Parent_SKU).ToList();
					List<string> diferences;

					if (campaignsImagesData.ToList()?.Count < cosmosCampaigns?.Count)
						diferences = parentSKUs.Except(omegaIdsSQL).ToList();
					else
						diferences = omegaIdsSQL.Except(parentSKUs).ToList();

					_plasmaLogger.WriteLog(null, LogCodes.Error, errorDescription: $"Error: The number of campaigns in SQL ({campaignsImagesData.ToList()?.Count} is the diferent then the one from Cosmos ({cosmosCampaigns?.Count}). Id's not matched: {string.Join(",", diferences)})");
					throw new Exception("Error retrieving information");
				}
			}
		}

        /// <summary>
        /// Send the request to the marketplace
        /// </summary>
        /// <returns></returns>
		protected internal override Task SendRequestToMarketplaceAsync()
        {
            foreach (var cosmosCampaign in cosmosCampaigns)
			{
				UpdatePending(cosmosCampaign);
			}

            return Task.CompletedTask;
        }

        private void UpdatePending(Campaign campaign)
        {
            List<int> batchUpdate;
            if (campaignsImagesData.Any())
            {
                var campaignImagesData = campaignsImagesData.FirstOrDefault(x => x.OmegaId == campaign.Id);
                if (campaignImagesData != null)
                {
                    var previousStatus = campaignImagesData.ValidationStatus;
					campaignImagesData.SetValidationStatus(CampaignStatus.ProcessingImages);
                    try
                    {
                        _campaignRepository.UpdateCampaignProcessingImages(campaignImagesData, statusFrom: previousStatus, batchUpdate: out batchUpdate);
                    }
                    catch (Exception ex)
                    {
                        _plasmaLogger.WriteLog(campaignImagesData.OmegaId, LogCodes.Error, errorDescription: $"Error changing validation status to {campaignImagesData.ValidationStatus}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                        throw;
                    }
                }
            }
        }

        private async Task<bool> SendBatchBus(BatchSQL batch, int countryDelegationId)
		{
			return await _batchServiceBusSender.SendBatchBus(batch,countryDelegationId);
		}

		/// <summary>
		/// Process the results of the campaign feeds sent to the marketplace
		/// </summary>
		/// <returns></returns>
		protected internal override async Task<bool> ProcessResultAsync()
		{
			bool result = true;
            foreach (var campaign in cosmosCampaigns)
            {
				result &= await ProcessResultInACampaign(campaign);
            }
            return result;
		}

        private async Task<bool> ProcessResultInACampaign(Campaign campaign)
        {
            string campaignId = campaign.Id;
            var imageList = _imageHelper.GetCampaignImages(campaign);
            var campaignImagesData = campaignsImagesData.FirstOrDefault(x => x.OmegaId == campaign.Id);
            //When we read info, we test this
            if (campaignImagesData == null)
            {
                _plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Campaign doesn't exist {campaign.Id} in SQL");
				return false;
			}
            else
            {
                if (imageList?.Count() > 0)
                {
                    try
                    {
                        await ProcessCampaign(campaign, campaignImagesData, imageList, campaignId);
                    }
                    catch(Exception ex)
                    {
						CampaignGroupFeeds campaignGroupFeeds = ManualMapToCampaignGroupFeed(campaignImagesData);
						await ProcessErrorImageCampaign(campaign, campaignGroupFeeds, $"Campaign {campaign.Id} internal error processing images", true);
						_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Campaign {campaign.Id} error processing images", exceptionMessage : CustomJsonConvert.SerializeObject(ex));
						return false;
					}
                }
                else
                {
                    CampaignGroupFeeds campaignGroupFeeds = ManualMapToCampaignGroupFeed(campaignImagesData);
                    await ProcessErrorImageCampaign(campaign, campaignGroupFeeds, $"Campaign {campaign.Id} haven't got any images", true);
                    _plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Campaign {campaign.Id} haven't got any images");
					return false;
				}
            }
			return true;
        }

        private IEnumerable<CampaignGroupFeeds.CampaignFeed> FillCampaigns(CampaignImagesData p)
        {
			return new List<CampaignGroupFeeds.CampaignFeed>()
			{
				new CampaignGroupFeeds.CampaignFeed(p.OmegaId,p.Id,p.CampaignCountryId,p.OwnerCode,p.OwnerSubscriptionFilter,
					 p.CountryCode,p.CampaignGroupSKU,
					 p.CampaignGroupId,
					 p.ErrorDetail,
					 p.LaunchDate,
					 p.DueDate,
					 p.ParentSKU,
					 p.ValidationStatus)
			};

		}

        private List<CampaignGroupFeeds.CountryDelegationFeed> FillGroupCountryDelegation(ICollection<CampaignImagesData.CampaignGroupCountryDelegationImagesData> campaignGroupCountryDelegation)
        {
			if (!(campaignGroupCountryDelegation?.Any() ?? false))
			{
				return null;
			}
			return campaignGroupCountryDelegation.Select(p => new CampaignGroupFeeds.CountryDelegationFeed()
			{
				CountryDelegationId = p.CountryDelegationId,
				ExternalId = p.ExternalId,
				MarketplaceId = p.MarketplaceId,
				PublicationDate = p.PublicationDate,
				PublicationErrorDetail = p.PublicationErrorDetail,
				SubmissionError = p.PublicationErrorDetail,
				PublicationStatus = p.PublicationStatus
			}).ToList();
		}

        private CampaignGroupFeeds.CampaignParentFeed FillCampaignParent(CampaignImagesData campaignImagesData)
        {            

			return new CampaignGroupFeeds.CampaignParentFeed()
			{
				SKU = campaignImagesData.ParentSKU,
				CampaignParentCountryDelegation = FillParentCountryDelegation(campaignImagesData.CampaignParentCountryDelegations?.ToList())
			};
        }

        private List<CampaignGroupFeeds.CountryDelegationFeed> FillParentCountryDelegation(List<CampaignImagesData.CampaignGroupCountryDelegationImagesData> campaignParentCountryDelegation)
		{
			if (!(campaignParentCountryDelegation?.Any() ?? false))
			{
				return null;
			}
			return campaignParentCountryDelegation.Select(p => new CampaignGroupFeeds.CountryDelegationFeed()
			{
				CountryDelegationId = p.CountryDelegationId,
				ExternalId = p.ExternalId,
				MarketplaceId = p.MarketplaceId,
				PublicationDate = p.PublicationDate,
				PublicationErrorDetail = p.PublicationErrorDetail,
				SubmissionError = p.PublicationErrorDetail,
				PublicationStatus = p.PublicationStatus
			}).ToList();
		}

		/// <summary>
		/// Updates campaings when finish process images.
		/// If the launch date is less or equal to now, change all the statuses of the
		/// campaignGroupCountryDelegation with current status = 'Waiting'
		/// </summary>
		/// <param name="campaign"></param>
		/// <param name="campaignImagesData"></param>
		/// <param name="imageList"></param>
		/// <param name="campaignId"></param>
		/// <returns></returns>
		protected internal virtual async Task<(bool, string)> UpdateCampaignsImagesOK(Campaign campaign, CampaignImagesData campaignImagesData, List<Image> imageList, string campaignId)
		{
			string errorMessage = string.Empty;

			var previousStatus = campaignImagesData.ValidationStatus;
			var newStatusCampaign = CampaignStatus.Created.ToString();

			//Set campaign validation status
			campaignImagesData.SetValidationStatus(CampaignStatus.Created);

			var campaignGroupCountryDelegations = campaignImagesData.CampaignGroupCountryDelegations.Where(x => x.PublicationStatus == CampaignMarketplaceStatus.Waiting.ToString());
			foreach (var campaignGroupCountryDelegation in campaignGroupCountryDelegations)
			{
				campaignGroupCountryDelegation.Create(campaignImagesData.LaunchDate);
			} 
			var batchUpdate = new List<int>();
			try
			{
				_campaignRepository.UpdateCampaignCreatedFromProcessingImages(campaignImagesData, statusFrom: previousStatus, batchUpdate: out batchUpdate);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Campaign update problem after process images {campaign.Id} in SQL: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				errorMessage = ex.Message;
				return (false, errorMessage);
			}

			//If an error occurs updating cosmos, after processing ok images and updating sql, we considerer the process ok
			campaign.CampaignStatus = CampaignStatus.Created.Code;
			try
			{
				var campaignUpdated = await _campaignCosmosServices.UpdateCampaign(campaign, campaign.CountryDelegationId.ToString());
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error updating campaign {campaign.Id} in cosmos after process it ok", exceptionMessage: ex.Message);
			}

			try
			{
				if (batchUpdate.Any())
				{					

					var batchs = (_batchRepository.GetByListId(batchUpdate)).ToList();
					if (batchs?.Any() ?? false)
					{
						var countryDelegationId = _countryDelegationRepository.GetCountryDelegationIdByOwnerMarketplaceId(campaignImagesData.OwnerId,MarketplaceEnum.ALDFlex.MarketplaceId);
						if (!countryDelegationId.HasValue)
						{
							_plasmaLogger.WriteLog($"Process Images: No country delegation id to send sb batch message", LogCodes.Warning, string.Empty, errorDescription: $"Process Images: No country delegation id to send sb batch message CampaignId:{campaignImagesData.Id} - BatchId:{batchs.FirstOrDefault().Id}");
						}
						else
						{

							foreach (var batch in batchs)
							{
								await SendBatchBus(batch, countryDelegationId.Value);
							}
						}
					}
				}
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error sending batchs to service bus: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			return (true, errorMessage);
		}

		/// <summary>
		/// Process Images, if everything is ok, update status in SQL. Update status in cosmos
		/// </summary>
		/// <param name="campaign"></param>
		/// <param name="campaignImagesData"></param>
		/// <param name="imageList"></param>
		/// <param name="campaignId"></param>
		/// <returns></returns>
		protected internal virtual async Task ProcessCampaign(Campaign campaign, CampaignImagesData campaignImagesData, List<Image> imageList, string campaignId)
        {
            bool result = true;
            bool imagesOk = true;
			string errorMessage = string.Empty;
			List<ImageSQL> imageSQLList = null;
            try
            {
                imageSQLList = _imageRepository.GetImagesByIds(imageList.Select(p => p.Id).ToList());
            }
            catch (Exception ex)
            {
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error processing images for campaign. Getting images by ids", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
            var resultProcces = new List<ProcessImageResultModel>();

			try
			{
				imagesOk = await ProcessCampaignImages(imageList, imageSQLList, resultProcces, campaign);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error processing images for campaign: {ex.Message}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
            
			//Change campaign status to Created
            if (imagesOk)
            {
				(result, errorMessage) = await UpdateCampaignsImagesOK(campaign, campaignImagesData, imageList, campaignId);
			}
            else
            {              
                result = false;
                var list = resultProcces.Where(y => y.ResultProcess.Uploaded == false).Select(x => $"The image: {x.ImageId} for the campaign {campaign.Id} have the next error: {x.ResultProcess.ErrorDescription}");
                errorMessage = string.Join(',', list);
                _plasmaLogger.WriteLog(campaignId, LogCodes.CampaignValidation, errorDescription: $"Error processing images {campaign.Id} {errorMessage}");
            }
			
			if (!result)
			{
				//Change campaign status to imagesError
				try
                {
                    CampaignGroupFeeds campaignGroupFeeds = ManualMapToCampaignGroupFeed(campaignImagesData);
                    await ProcessErrorImageCampaign(campaign, campaignGroupFeeds, errorMessage, true);
                }
                catch (Exception ex)
				{
					_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error processing error image campaign: {ex.Message}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					throw;
				}

				//Delete the uploaded images from the blob.
				bool deleted;
				try
				{
					deleted = await _imageHelper.DeleteImagesFromBlob(imageList, _azureStorageConfig, campaign.Id);
				}
				catch (Exception ex)
				{
					_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error deleting images after an error processing them {campaignId}: {ex.Message}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					deleted = false;
				}
				if (deleted)
				{
					_plasmaLogger.WriteLog(campaignId, LogCodes.ProcessImageKo, errorDescription: $"Images deleted correctly for campaign {campaignId}.");
				}
				else
				{
					_plasmaLogger.WriteLog(campaignId, LogCodes.ProcessImageKo, errorDescription: $"Images deleted with errors for campaign {campaignId}.");
				}

				_plasmaLogger.WriteLog(campaignId, LogCodes.ProcessImageKo, errorDescription: $"Images processed with errors for campaign {campaignId}. {errorMessage}");
			}
			else
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.ProcessImageOk, errorDescription: $"Images processed correctly for campaign {campaignId}. {errorMessage}");
			}
        }

        private CampaignGroupFeeds ManualMapToCampaignGroupFeed(CampaignImagesData campaignImagesData)
        {
            return new CampaignGroupFeeds()
            {
                Id = campaignImagesData.CampaignGroupId,
                SKU = campaignImagesData.CampaignGroupSKU,
                CampaignParent = FillCampaignParent(campaignImagesData),
                CampaignGroupCountryDelegation = FillGroupCountryDelegation(campaignImagesData.CampaignGroupCountryDelegations.ToList()),
                Campaigns = FillCampaigns(campaignImagesData),
                OwnerCode = campaignImagesData.OwnerCode
			};
        }

		/// <summary>
		/// Process the error when something fails into the process images result
		/// </summary>
		/// <param name="campaign"></param>
		/// <param name="campaignGroupSQL"></param>
		/// <param name="errorMessage"></param>
		/// <param name="serviceBusMessage"></param>
		/// <returns></returns>
		protected internal virtual async Task ProcessErrorImageCampaign(Campaign campaign, CampaignGroupFeeds campaignGroupSQL, string errorMessage, bool serviceBusMessage)
		{
			var countryDelegationIds = campaignGroupSQL.CampaignGroupCountryDelegation.Any() ? campaignGroupSQL.CampaignGroupCountryDelegation.Select(x=> x.CountryDelegationId).ToList() : new List<int>();
			foreach(var countryDelegationId in countryDelegationIds)
            {
				await _processResultCampaign.ProcessErrorCampaign(campaign, campaignGroupSQL, errorMessage, serviceBusMessage, ActionEvolution.ErrorUpdateImages, countryDelegationId, fromImages: true, notes: $"To {CampaignMarketplaceStatus.PublishingError} processing images", updateCampaignStatus: true);
			}
		}

		

		/// <summary>
		/// Process all the images of one campaign.
		/// </summary>
		/// <param name="imageList"></param>
		/// <param name="imageSQLList"></param>
		/// <param name="resultProcces"></param>
		/// <param name="campaign"></param>
		/// <returns></returns>
		protected internal virtual async Task<bool> ProcessCampaignImages(List<Image> imageList, List<ImageSQL> imageSQLList, List<ProcessImageResultModel> resultProcces, Campaign campaign)
		{
			bool updatedImages = true;

			int i = 1;
			string filename = "main";

			foreach (var image in imageList)
			{
				var imageSQL = imageSQLList.Find(x => x.ImageOmegaId == image.Id);

				if (imageSQL != null)
				{
					if (i != 1)
						filename = "otherimages" + i.ToString();

					if (image.View == ViewTypeEnum.CustomizedBuyerImage.ToString())
						filename = "customizedbuyerimage";

					var result = await _imageHelper.ProcessImage(image, _azureStorageConfig, campaign.Id, filename, campaign.MarketplaceId);

					resultProcces.Add(new ProcessImageResultModel
					{
						ResultProcess = result,
						ImageId = image.Id
					});

					var imageCampaing = GetCampaignImage(campaign, image);

					if (result.Uploaded)
					{

						if (imageCampaing != null)
						{
							imageSQL.SetCorrectUrlStorage(result.UrlStorage);

							image.StatusImage = ImageStatus.SavedBlobStorage;
							image.UrlStorage = result.UrlStorage;

							imageCampaing.StatusImage = ImageStatus.SavedBlobStorage;
							imageCampaing.UrlStorage = result.UrlStorage;
						}
					}
					else
					{
						imageSQL.SetError();
						imageCampaing.StatusImage = ImageStatus.ErrorStatus;
						image.StatusImage = ImageStatus.ErrorStatus;
                        _plasmaLogger.WriteLog(campaign?.CampaignId, LogCodes.CampaignValidation, errorDescription:$"1. Error uploading image {result.ErrorDescription}");
                        updatedImages = false;
					}

					try
					{
						_imageRepository.UpdateWithEvolution(imageSQL, source: "ImageProcessorAPI", notes:"Update Images");
					}
					catch (Exception ex)
					{
						_plasmaLogger.WriteLog(campaign?.CampaignId, LogCodes.Error, errorDescription: "2. Error uploading image", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
						updatedImages = false;
					}
				}
				else
				{
					updatedImages = false;
					resultProcces.Add(new ProcessImageResultModel
					{
						ResultProcess = new ImageProcessorResponse() { Uploaded = false, ErrorDescription = $"Internal error with the campaign {image.CampaignIdOmega}" },
						ImageId = image.Id
					});
					_plasmaLogger.WriteLog(campaign?.CampaignId, LogCodes.ProcessImageKo, JsonConvert.SerializeObject(image), errorDescription:$"Internal error with the campaign {image.CampaignIdOmega}. Image not found)");
				}
				i++;
			}

			return updatedImages;
		}

		/// <summary>
		/// Get the image of one campaign
		/// </summary>
		/// <param name="campaign"></param>
		/// <param name="image"></param>
		/// <returns></returns>
		private Image GetCampaignImage(Campaign campaign, Image image)
		{
			foreach (var item in campaign.I18NItems)
			{
				if (item.Car != null)
				{
					var imageRes = item.Car.Images.Where(x => x.Id == image.Id).FirstOrDefault();
					if (imageRes != null)
						return imageRes;
					imageRes = item.Car.OtherImages?.Where(x => x.Id == image.Id).FirstOrDefault();
					if (imageRes != null)
						return imageRes;
				}
				if (item.Bike != null)
				{
					var imageRes = item.Bike.Images.Where(x => x.Id == image.Id).FirstOrDefault();
					if (imageRes != null)
						return imageRes;
					imageRes = item.Bike.OtherImages?.Where(x => x.Id == image.Id).FirstOrDefault();
					if (imageRes != null)
						return imageRes;
				}
			}

			return null;
		}       
	}
}


Sólo tengo que cubrir estos dos métodos:

UpdateCampaignsImagesOK
ProcessCampaignImages

