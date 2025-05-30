Ahora necesito cubrir los métodos UpdateSQLCampaign y UpdateCosmosCampaign de esta clase:

using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCustomFluentValidator;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.CampaignService;
using Ald.Omega.Dispatcher.Domain.Enums;
using AutoMapper;
using Infrastructure;
using Infrastructure.Exceptions;
using Newtonsoft.Json;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Campaign;
using Omega.Business.Models.Campaign.Creation;
using Omega.Business.Models.Campaign.Modification;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;


[assembly: InternalsVisibleTo("XUnitTestPlasma2API")]
namespace Ald.Omega.Dispatcher.Application.Campaigns
{
	/// <summary>
	/// Business operations for campaigns
	/// </summary>
	public partial class CampaignService
	{
		private static readonly SemaphoreSlim mutex = new SemaphoreSlim(1, 1);

		/// <summary>
		/// Process patch operations of campaign draft
		/// </summary>
		/// <param name="id"></param>        
		/// <param name="campaignCosmos"></param>        
		/// <param name="campaignSQL"></param>        
		/// <returns></returns>        
		public async Task<(PatchProcessResult, Dictionary<string, List<int>>)> PatchCampaignDraft(string id, Campaign campaignCosmos, CampaignSQL campaignSQL)
		{
			Dictionary<string, List<int>> operationIds = null;
			CampaignResultCodes resultCode = CampaignResultCodes.Ok;
			string description = "Draft publish successfully";
			string logDescription = string.Empty;
			LogCodes logCode = LogCodes.CampaignUpdatedIntoPlasma;

			// Update campaignsSQL
			try
			{
				//Version 1: Allways generate request of submit campaign.
				operationIds = _campaignRepository.PatchDraft(campaignSQL, countryDelegationId: null);
			}
			catch (Exception ex)
			{
				logDescription = $"{ex.Message} - Draft: {id}";
				resultCode = CampaignResultCodes.BadRequest;
				description = "Error publishing draft in SQL.";
			}

			// Update campaignCosmos
			try
			{
				campaignCosmos.Draft = false;
				await _campaignCosmoServices.UpdateCampaign(campaignCosmos, campaignCosmos.CountryDelegationId);
			}
			catch (Exception ex)
			{
				logDescription = $"{ex.Message} - Draft: {id}";
				resultCode = CampaignResultCodes.BadRequest;
				description = "Error publishing draft in Cosmos.";
			}

			_plasmaLogger.WriteLog(id, logCode, JsonConvert.SerializeObject(campaignCosmos), errorDescription: logDescription);
			return (new PatchProcessResult(resultCode, description), operationIds);
		}

		/// <summary>
		/// Modify the metadata of a published campaign
		/// </summary>
		/// <param name="command"></param>
		/// <returns></returns>
		public async Task<(UpdateResult, Dictionary<string, List<int>>)> ModifyMetadataAsync(ModifyCampaignMetadataCommand command)
		{
			Dictionary<string, List<int>> operationIds = null;
			Campaign campaignModified = null;
			var campaignIdLog = command.CampaignCosmos.CountrySource + " " + command.CampaignCosmos.CampaignId;
			var receivedJson = JsonConvert.SerializeObject(command.CampaignModel);

			_plasmaLogger.WriteLog(campaignIdLog, LogCodes.CampaignReceived, receivedjson: receivedJson);

			try
			{
				await mutex.WaitAsync();

				var areEqual = CheckCampaignModificationDtoEqualCampaignStoredData(command.CampaignModel, command.CampaignSQL, command.CampaignCosmos);

				if (areEqual)
				{
					//Update Cosmos campaign
					UpdateCosmosCampaign(command.CampaignModel, command.CampaignCosmos);
					_campaignRepository.AddEvolutionUpdateCampaign(command.CampaignSQL, "Metadata : no changes, no request", command.BatchId);
					return (UpdateResult.ModificationNotMade, operationIds);
				}
			}
			catch (AutoMapperMappingException ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Automapper : Error mapping CampaignModelModificationDTO " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping CampaignModelModificationDTO " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			finally
			{
				mutex.Release();
			}

			//Update Cosmos campaign
			try
			{
				//Configure cosmos campaign            
				UpdateCosmosCampaign(command.CampaignModel, command.CampaignCosmos);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, string.Empty, errorDescription: "Error mapping campaignCosmos in Modify Metadata.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			//update SQL campaign
			try
			{
				UpdateSQLCampaign(command.CampaignModel, command.CampaignSQL);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error mapping campaignSQL in Modify Metadata.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			//Insert into SQL			
			try
			{
				var modifyMetadataResult = _campaignRepository.ModifyCampaignMetadata(command.CampaignCosmos.CountrySource, command.CampaignSQL, "OmegaAPI", "Modify Metadata", command.BatchId);
				operationIds = modifyMetadataResult.Item2;
			}
			catch (ExistingCampaignParentException ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, null, receivedjson: receivedJson, errorDescription: "Error in Modify Metadata: already exists other campaign parent with unique data", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (ConflictException ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Warning, receivedjson: receivedJson, errorDescription: "Conflict updating metadata", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error updating full campaign with evolution in Modify Metadata.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			//Insert into Cosmos
			try
			{
				campaignModified = await _campaignCosmoServices.UpdateCampaign(command.CampaignCosmos, command.CampaignCosmos.CountryDelegationId);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error updating campaign in Cosmos.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			if (campaignModified == null)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error updating campaign in Cosmos.");
				return (UpdateResult.ModificationNotMade, operationIds);
			}

			_plasmaLogger.WriteLog(campaignIdLog, LogCodes.OmegaFinishedProcessingNewCampaign);
			return (UpdateResult.Ok, operationIds);
		}

		/// <summary>
		/// Check if the put modification model is different to stored data and will made modifications or not
		/// </summary>
		/// <param name="campaignModel"></param>
		/// <param name="campaignSQL"></param>
		/// <param name="campaignCosmos"></param>
		/// <returns></returns>
		internal protected virtual bool CheckCampaignModificationDtoEqualCampaignStoredData(CampaignModelModificationDTO campaignModel, CampaignSQL campaignSQL, Campaign campaignCosmos)
		{
			var campaignModelModificated = _mapper.Map<CampaignModelModificationDTO>(campaignCosmos);
			campaignModelModificated.I18NItems = new List<I18nItemsMetadataModel>();
			if (campaignCosmos.I18NItems != null)
			{
				foreach (var i18nItems in campaignCosmos.I18NItems)
				{
					campaignModelModificated.I18NItems.Add(_mapper.Map<I18nItemsMetadataModel>(i18nItems));
				}
			}
			if (campaignModelModificated.I18NItems.Any() && campaignModelModificated.I18NItems[0].Car != null)
			{
				campaignModelModificated.I18NItems[0].Car.ColorName = campaignSQL.CampaignGroup?.Car?.ColorName;
				campaignModelModificated.I18NItems[0].Car.Configuration = campaignSQL.CampaignGroup?.Car?.Configuration;
				campaignModelModificated.I18NItems[0].Car.EngineType = campaignSQL.CampaignGroup?.Car?.EngineType;
				campaignModelModificated.I18NItems[0].Car.InteriorColorName = campaignSQL.CampaignGroup?.Car?.InteriorColorName;
				campaignModelModificated.I18NItems[0].Car.VehicleSKU.PlateNumber = campaignSQL.CampaignGroup?.PlateNumber;

				campaignModelModificated.I18NItems[0].Car.BodyStyle = campaignSQL.CampaignGroup.Car.CampaignParent.BodyStyle;
				campaignModelModificated.I18NItems[0].Car.Brand = campaignSQL.CampaignGroup.Car.CampaignParent.BrandName;
				campaignModelModificated.I18NItems[0].Car.DriveSystem = campaignSQL.CampaignGroup.Car.CampaignParent.DriveSystem;
				campaignModelModificated.I18NItems[0].Car.EngineDisplacement = campaignSQL.CampaignGroup.Car.CampaignParent.EngineDisplacement;
				campaignModelModificated.I18NItems[0].Car.FuelType = campaignSQL.CampaignGroup.Car.CampaignParent.FuelType;
				campaignModelModificated.I18NItems[0].Car.MaximumHorsepower = campaignSQL.CampaignGroup.Car.CampaignParent.MaximumHorsepower;
				campaignModelModificated.I18NItems[0].Car.MaximumOutputPower = campaignSQL.CampaignGroup.Car.CampaignParent.MaximumOutputPower;
				campaignModelModificated.I18NItems[0].Car.ModelName = campaignSQL.CampaignGroup.Car.CampaignParent.ModelName;
				campaignModelModificated.I18NItems[0].Car.Year = campaignSQL.CampaignGroup.Car.CampaignParent.ModelYear;
				campaignModelModificated.I18NItems[0].Car.ModelYearRange = campaignSQL.CampaignGroup.Car.CampaignParent.ModelYearRange;
				campaignModelModificated.I18NItems[0].Car.TransmissionType = campaignSQL.CampaignGroup.Car.CampaignParent.TransmissionType;
			}
			campaignModelModificated.Category = campaignSQL.CampaignGroup?.Category;

			return campaignModel == campaignModelModificated;
		}

		/// <summary>
		/// Update the information of the campaign SQL
		/// </summary>
		/// <param name="campaignModel"></param>
		/// <param name="campaignSQL"></param>
		internal protected virtual void UpdateSQLCampaign(CampaignModelModificationDTO campaignModel, CampaignSQL campaignSQL)
		{
			campaignSQL.CampaignGroup.SetCategory(campaignModel.Category);
			campaignSQL.CampaignGroup.SetPlateNumber(campaignModel.I18NItems[0].Car?.VehicleSKU?.PlateNumber);

			campaignSQL.CampaignGroup.Car.SetUniqueProperties(
				campaignModel.I18NItems[0].Car.ColorName,
				campaignModel.I18NItems[0].Car.Configuration,
				campaignModel.I18NItems[0].Car.EngineType,
				campaignModel.I18NItems[0].Car.InteriorColorName);

			campaignSQL.CampaignGroup.Car.CampaignParent.SetUniqueProperties(
				campaignModel.I18NItems[0].Car.BodyStyle,
				campaignModel.I18NItems[0].Car.Brand,
				campaignModel.I18NItems[0].Car.DriveSystem,
				campaignModel.I18NItems[0].Car.EngineDisplacement.Value,
				campaignModel.I18NItems[0].Car.FuelType,
				campaignModel.I18NItems[0].Car.MaximumHorsepower,
				campaignModel.I18NItems[0].Car.MaximumOutputPower,
				campaignModel.I18NItems[0].Car.ModelName,
				campaignModel.I18NItems[0].Car.Year,
				campaignModel.I18NItems[0].Car.ModelYearRange,
				campaignModel.I18NItems[0].Car.TransmissionType);
		}

		/// <summary>
		/// Update the information of the campaign
		/// </summary>
		/// <param name="campaignModel"></param>
		/// <param name="campaignCosmos"></param>
		internal protected virtual void UpdateCosmosCampaign(CampaignModelModificationDTO campaignModel, Campaign campaignCosmos)
		{
			campaignCosmos.Category = campaignModel.Category;
			campaignCosmos.ConditionType = campaignModel.ConditionType;
			campaignCosmos.Currency = campaignModel.Currency;
			campaignCosmos.FirstRegistrationDate = string.IsNullOrEmpty(campaignModel.FirstRegistrationDate) ? new Nullable<DateTime>() : DateTime.Parse(campaignModel.FirstRegistrationDate);
			campaignCosmos.Location = campaignModel.Location;
			campaignCosmos.Mileage = campaignModel.Mileage;
			campaignCosmos.MileageUnitOfMeasure = campaignModel.MileageUnitOfMeasure;
			campaignCosmos.PartnerBrand = campaignModel.PartnerBrand;
			campaignCosmos.PartnerLogo = campaignModel.PartnerLogo;
			campaignCosmos.PreviousOwnerCount = campaignModel.PreviousOwnerCount;
			campaignCosmos.SubconditionType = campaignModel.SubconditionType;
			campaignCosmos.Vat = campaignModel.Vat;
			campaignCosmos.YearFirstRegistration = campaignModel.YearFirstRegistration;
			campaignCosmos.WarrantyDuration = campaignModel.WarrantyDuration;
			campaignCosmos.WarrantyDurationUnitOfMeasure = campaignModel.WarrantyDurationUnitOfMeasure;
			//I18Items
			foreach (var i18nItemsMoodel in campaignModel.I18NItems)
			{
				var i18nItems = campaignCosmos.I18NItems.SingleOrDefault(x => x.Locale == i18nItemsMoodel.Locale);
				if (i18nItems == null)
				{
					continue;
				}
				_mapper.Map(i18nItemsMoodel, i18nItems);
			}
		}

		/// <summary>
		/// Check: 
		/// - if new fields and current campaign status not allow the put for the campaign -> Result false
		/// - If the campaign is for Amz, is published and has not ASIN -> Result false
		/// - If the campaign is not a draft, status is not PublishingError. is for Amz and pricings have changed -> Result false
		/// </summary>
		/// <param name="campaignModel"></param>
		/// <param name="currentCampaign"></param>
		/// <param name="campaignCountryDelegations"></param>
		/// <param name="onlyMetadata"></param>
		/// <returns></returns>
		public ValidationResultObject ValidateAllowPut(ValidateAllowPutCommand command)
		{
			ValidationResultObject validationResult = null;
			var currentGroup = command.CurrentCampaign.CampaignGroup;
			var currentParent = currentGroup.Car.CampaignParent;
			var parentCars = currentParent.Cars.ToList();
			var groupCampaigns = currentGroup.Campaigns;

			//Allow put
			CampaignAllowModificationValidator validator = null;

			try
			{
				validator = GetCampaignAllowModificationValidator(command.CampaignModel, command.CurrentCampaign, command.CampaignCountryDelegations, command.OnlyMetadata, currentGroup, currentParent, parentCars, groupCampaigns);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error creating CampaignAllowModificationValidator object for campaign {command.CurrentCampaign.OmegaId}: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			try
			{
				validationResult = validator.Validate();
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error in ValidateAllowPut: {command.CurrentCampaign.OmegaId} error: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}

			return validationResult;
		}

		/// <summary>
		/// Return the CampaignAllowModificationValidator
		/// </summary>
		/// <param name="campaignModel"></param>
		/// <param name="currentCampaign"></param>
		/// <param name="campaignCountryDelegations"></param>
		/// <param name="onlyMetadata"></param>
		/// <param name="currentGroup"></param>
		/// <param name="currentParent"></param>
		/// <param name="parentCars"></param>
		/// <param name="groupCampaigns"></param>
		/// <returns></returns>
		internal protected virtual CampaignAllowModificationValidator GetCampaignAllowModificationValidator(CampaignModelCreationDTO campaignModel, CampaignSQL currentCampaign, List<CountryDelegationSecurityData> campaignCountryDelegations, bool onlyMetadata, CampaignGroupSQL currentGroup, CampaignParentSQL currentParent, IEnumerable<CarSQL> parentCars, IEnumerable<CampaignSQL> groupCampaigns)
		{
			return new CampaignAllowModificationValidator(campaignModel, currentCampaign, currentGroup, currentParent, parentCars, groupCampaigns, campaignCountryDelegations, onlyMetadata);
		}


		/// <summary>
		/// Delete and create a campaign Not published and in an error state
		/// </summary>
		/// <param name="command"></param>
		/// <returns></returns>
		public async Task<CampaignModel> DeleteCreateCampaign(CampaignCreateCommand command)
		{
			bool deleted = false;

			Dictionary<string, List<string>> validationErrorDescription = new Dictionary<string, List<string>>();
			CampaignSQL campaignSQL = null;
			string campaignIdLog = string.Empty;
			string receivedJson = string.Empty;
			List<Image> imageList = null;

			try
			{
				campaignSQL = _campaignRepository.GetByIds(command.CampaignId, IdType.SKU, (bool)command.Draft, command.Owner, command.CountrySource, includeImages: false, includePricings: false, includeParentGroups: false, includoGroupCampaigns: false, includeCarmarketplace: false);
				if (campaignSQL == null)
				{
					_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Campaign not found.");
					return null;
				}
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error Getting campaign.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			Campaign campaign = null;
			try
			{
				campaign = await _campaignCosmoServices.GetCampaignByIdAsync(campaignSQL.OmegaId);
				if (campaign != null)
				{
					campaignIdLog = campaign.CountrySource + " " + campaign.CampaignId;
					receivedJson = campaign != null ? JsonConvert.SerializeObject(campaign) : null;
				}
				else
				{
					_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Campaign not found in Cosmos.");
					return null;
				}
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error Getting campaign in cosmos.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			try
			{
				imageList = _imageHelper.GetCampaignImages(campaign);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error getting images.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			try
			{
				if (imageList != null)
				{
					//Remove images from blob.
					deleted = await _imageHelper.DeleteImagesFromBlob(imageList, _azureStorageConfig, campaign.Id);
				}
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: $"Error Deleting Images from Blob. You have to delete it manually for campaign  {campaign.CampaignId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}

			if (deleted)
			{
				try
				{
					CampaignModel returnCampaign = null;
					var countryDelegations = command.CampaignCreationData.CountryDelegations;
					var mainCountryDelegation = countryDelegations.FirstOrDefault();

					if (mainCountryDelegation != null)
					{
						bool allowDuplicatedGroups = AllowDuplicatedGroups(mainCountryDelegation);

						//Configure Cosmos campaign
						campaign = FillCosmosCampaign(command, mainCountryDelegation.Id);
						//Recover the current campaign id
						campaign.Id = campaignSQL.OmegaId;
						//Configure SQL campaign
						var campaignData = FillCampaignData(command, campaign, countryDelegations, command.Owner, campaignSQL.OmegaId);

						await _campaignUnitOfWork.DeleteCreateCampaign(campaignData, campaign, countryDelegations, command.CampaignCreationData.BatchId, allowDuplicatedGroups);

						//Configure return model campaign
						returnCampaign = FillReturnCampaign(command, campaignSQL, campaign);

						_plasmaLogger.WriteLog(campaignSQL.Id.ToString(), LogCodes.CampaignUpdatedIntoPlasma, receivedjson: receivedJson);
					}

					return returnCampaign;
				}
				catch (CampaignWithOrdersException)
				{
					throw;
				}
				catch (Exception ex)
				{
					_plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, $"Error updating campaign {ex.Message}", CustomJsonConvert.SerializeObject(ex));
					throw;
				}
			}
			return null;
		}
	}
}



Esta es la clase de test que hay, así que hay que seguir la misma línea:

using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using ALD.RepositoryBaseCosmosDB.Settings;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using ImageProcessor.Models;
using Infrastructure;
using MarketplaceCommunicator;
using MarketplaceCommunicator.Helpers;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Localization;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Models.Campaign;
using Omega.Business.Models.Campaign.Creation;
using Omega.Business.Models.Campaign.Modification;
using RepositoryCosmosDB.Models;
using ServicesSQLServer.CampaignUnitOfWork;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.IO;
using System.Net.Http;
using System.Reflection;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCustomFluentValidator;
using System.Threading.Tasks;
using Infraestructure.Enums;
using Ald.Omega.Dispatcher.Application.Results;
using Ald.MasterDataServices;
using MediatR;
using Ald.Omega.Dispatcher.Application.Tests.Factories;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignModificationServiceTest_L0
    {
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IOwnerRepository> _ownerRepository;
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<IMapper> _mapper;
        private readonly Mock<ICampaignGroupRepository> _campaignGroupRepository;
        private readonly Mock<IConfiguration> _configuration;
        private readonly Mock<IOptionsSnapshot<CosmosConnectionSettings>> _connectionSettings;
        private readonly Mock<ICountryRepository> _countryRepository;
        private readonly Mock<IHttpClientFactory> _httpClientFactory;
        private readonly Mock<IOptions<Infrastructure.ServiceSettings>> _serviceSettings;
        private readonly Mock<ICampaignUnitOfWork> _campaignUnitOfWork;
        private readonly Mock<ICampaignGroupCountryDelegationRepository> _campaignGroupCountryDelegationRepository;
        private readonly Mock<ICampaignCosmosDBServices> _campaignCosmoServices;
        private readonly Mock<IImageHelper> _imageHelper;
        private readonly Mock<IOptions<AzureStorageConfig>> _azureStorageConfig;
        private readonly Mock<IStringLocalizerFactory> _localizerFactory;        
        private readonly Mock<ICampaignValidationService> _campaignValidationService;
        private readonly Mock<ICampaignImagesService> _campaignImagesService;
        private readonly Mock<IMasterDataService> _masterDataService;
        private readonly Mock<IValidator<CampaignCreateCommand>> _campaignValidator;    
        private CampaignCreateCommand _defaultCampaignCreateCommand = null;
        private Mock<CampaignService> campaignService;        

        public CampaignModificationServiceTest_L0()
        {
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _ownerRepository = new Mock<IOwnerRepository>();
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>();            
            _mapper = new Mock<IMapper>();
            _campaignGroupRepository = new Mock<ICampaignGroupRepository>();
            _configuration = new Mock<Microsoft.Extensions.Configuration.IConfiguration>();
            _connectionSettings = new Mock<IOptionsSnapshot<CosmosConnectionSettings>>();
            _countryRepository = new Mock<ICountryRepository>();
            _httpClientFactory = new Mock<IHttpClientFactory>();
            _campaignUnitOfWork = new Mock<ICampaignUnitOfWork>();
            _campaignGroupCountryDelegationRepository = new Mock<ICampaignGroupCountryDelegationRepository>();
            _campaignCosmoServices = new Mock<ICampaignCosmosDBServices>();
            _imageHelper = new Mock<IImageHelper>();
            _azureStorageConfig = new Mock<IOptions<AzureStorageConfig>>();
            _localizerFactory = new Mock<IStringLocalizerFactory>();
            _serviceSettings = new Mock<IOptions<Infrastructure.ServiceSettings>>();
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _plasmaLogger = new Mock<IPlasmaLogger>();            
            _campaignValidationService = new Mock<ICampaignValidationService>();
            _campaignImagesService = new Mock<ICampaignImagesService>();
            _masterDataService = new Mock<IMasterDataService>();
            _campaignValidator = new Mock<IValidator<CampaignCreateCommand>>();

            campaignService = GetDefaultCampaignService();

            //Setups
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
            _mapper.Setup(p => p.Map<Campaign, CampaignModel>(It.IsAny<Campaign>())).Returns(GetCampaignModel());
            _campaignCosmoServices.Setup(p => p.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(GetCampaign());
            _campaignCosmoServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(GetCampaign());            
            _campaignRepository.Setup(p => p.GetByIds(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(CampaignTestFactory.FillCampaignSQL());
            _imageHelper.Setup(p => p.GetCampaignImages(It.IsAny<Campaign>())).Returns(new List<Image>());
            _imageHelper.Setup(p => p.DeleteImagesFromBlob(It.IsAny<List<Image>>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>())).ReturnsAsync(true);

            _defaultCampaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign("1", "ES", "LDA");
        }        

        #region PatchCampaignDraft
        [Fact]
        public async Task PatchCampaignDraft_WithEverythingOk_ShouldReturnProcessResultOk()
        {
            //Arrange
            ProcessResult processResult = new ProcessResult(ResultCodes.Ok, "Draft publish successfully");
            var cServiceCustom = GetDefaultCampaignService();
            //Act
            var result = await cServiceCustom.Object.PatchCampaignDraft("123456", GetCampaign(), GetCampaignSQL());
            //Assert
            result.Item1.Should().BeEquivalentTo(processResult);
        }

        [Fact]
        public async Task PatchCampaignDraft_WithAnyException_ShouldReturnProcessResultBadRequest()
        {
            //Arrange
            ProcessResult processResult = new ProcessResult(ResultCodes.BadRequest, "Error publishing draft in SQL.");
            var cServiceCustom = GetDefaultCampaignService();
            _campaignRepository.Setup(p => p.PatchDraft(It.IsAny<CampaignSQL>(), It.IsAny<int?>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();
            //Act
            var result = await cServiceCustom.Object.PatchCampaignDraft("123456", GetCampaign(), GetCampaignSQL());
            //Assert
            result.Item1.Should().BeEquivalentTo(processResult);

            //Arrange
            processResult = new ProcessResult(ResultCodes.BadRequest, "Error publishing draft in Cosmos.");
            cServiceCustom = GetDefaultCampaignService();
            _campaignCosmoServices.Setup(p => p.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).Throws<Exception>();
            //Act
            result = await cServiceCustom.Object.PatchCampaignDraft("123456", GetCampaign(), GetCampaignSQL());
            //Assert
            result.Item1.Should().BeEquivalentTo(processResult);
        }
        #endregion

  //      #region ModifyCampaign
  //      [Fact]
  //      public async Task ModifyCampaign_WithEverythingOk_ShouldReturnProcessResultOk()
  //      {
  //          //Arrange
  //          var campaignModel = GetCampaignModel();
  //          var cServiceCustom = GetDefaultCampaignService();
            
  //          //Act
  //          var result = await cServiceCustom.Object.ModifyCampaign(_defaultCampaignCreateCommand);
  //          //Assert
  //          result.Item1.Should().BeEquivalentTo(campaignModel);
  //      }

		//[Fact]
  //      public async Task ModifyCampaign_WithAnyException_ShouldThrowException()
  //      {
  //          //Arrange
  //          var cServiceCustom = GetDefaultCampaignService();
  //          var campaignModel = GetCampaignModel();
            
  //          cServiceCustom.Setup(x => x.FillCosmosCampaign(It.IsAny<CampaignCreateCommand>(), It.IsAny<int>())).Throws<Exception>();
  //          //Act            
  //          Action act = () => cServiceCustom.Object.ModifyCampaign(_defaultCampaignCreateCommand).GetAwaiter().GetResult();
  //          //Assert
  //          act.Should().Throw<Exception>();

  //          //Arrange
  //          cServiceCustom = GetDefaultCampaignService();
  //          campaignModel = GetCampaignModel();
  //          cServiceCustom.Setup(x => x.MapCampaignModelToCampaignData(_defaultCampaignCreateCommand, It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<string>())).Throws<Exception>();
  //          //Act            
  //          act = () => cServiceCustom.Object.ModifyCampaign(_defaultCampaignCreateCommand).GetAwaiter().GetResult();
  //          //Assert
  //          act.Should().Throw<Exception>();            

  //          //Arrange
  //          cServiceCustom = GetDefaultCampaignService();
  //          campaignModel = GetCampaignModel();
  //          cServiceCustom.Setup(x => x.FillAllPricingsData(It.IsAny<Campaign>(), It.IsAny<CampaignData>())).Throws<Exception>();
  //          //Act            
  //          act = () => cServiceCustom.Object.ModifyCampaign(_defaultCampaignCreateCommand).GetAwaiter().GetResult();
  //          //Assert
  //          act.Should().Throw<Exception>();
            
  //          //Arrange
  //          cServiceCustom = GetDefaultCampaignService();
  //          campaignModel = GetCampaignModel();
  //          _campaignCosmoServices.Setup(p => p.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).Throws<Exception>();
  //          //Act            
  //          act = () => cServiceCustom.Object.ModifyCampaign(_defaultCampaignCreateCommand).GetAwaiter().GetResult();
  //          //Assert
  //          act.Should().Throw<Exception>();
  //      }
  //      #endregion

        #region ModifyMetadata
        [Fact]
        public async Task ModifyMetadata_WithEverythingOk_ShouldReturnModificationOkOrNotMade()
        {
            //Arrange
            var campaignModelModificationDTO = GetCampaignModelModification();
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
            cServiceCustom.Setup(x => x.CheckCampaignModificationDtoEqualCampaignStoredData(It.IsAny<CampaignModelModificationDTO>(), It.IsAny<CampaignSQL>(), It.IsAny<Campaign>())).Returns(false);
            _campaignRepository.Setup(p => p.AddEvolutionUpdateCampaign(It.IsAny<CampaignSQL>(), It.IsAny<string>(), It.IsAny<int?>()));
            //Act
            var result = await cServiceCustom.Object.ModifyMetadataAsync(new ModifyCampaignMetadataCommand(campaignModelModificationDTO, GetCampaignSQL(), GetCampaign(), "ES"));
            //Assert
            result.Item1.Should().Be(UpdateResult.Ok);

            //Arrange
            campaignModelModificationDTO = GetCampaignModelModification();
            campaignModel = GetCampaignModel();
            cServiceCustom = GetDefaultCampaignService();
            cServiceCustom.Setup(x => x.CheckCampaignModificationDtoEqualCampaignStoredData(It.IsAny<CampaignModelModificationDTO>(), It.IsAny<CampaignSQL>(), It.IsAny<Campaign>())).Returns(true);
            _campaignRepository.Setup(p => p.AddEvolutionUpdateCampaign(It.IsAny<CampaignSQL>(), It.IsAny<string>(), It.IsAny<int?>()));

            //Act
            result = await cServiceCustom.Object.ModifyMetadataAsync(new ModifyCampaignMetadataCommand(campaignModelModificationDTO, GetCampaignSQL(), GetCampaign(), "ES"));
            //Assert
            result.Item1.Should().Be(UpdateResult.ModificationNotMade);
        }
        [Fact]
        public void CheckCampaignModificationDtoEqualCampaignStoredData_WithEqualObjects_ShouldReturnTrue()
        {
            //Arrange
            var campaignModelModificationDTO = GetCampaignModelModification();
            campaignModelModificationDTO.I18NItems = new List<I18nItemsMetadataModel> { new I18nItemsMetadataModel { Locale = "es-ES" } };
            var cServiceCustom = GetDefaultCampaignService();
            var campaignCosmos = new Campaign()
                {
                    CountrySource = "ES",
                    CampaignId = "12345",
                    Currency = "EUR",
                    ActualStock = 1,
                    I18NItems = new List<I18nItems> { new I18nItems { Locale ="es-ES", Car = new Car()} }
                };
            _mapper.Setup(x => x.Map<CampaignModelModificationDTO>(It.IsAny<Campaign>())).Returns(campaignModelModificationDTO);
            _mapper.Setup(x => x.Map<I18nItemsMetadataModel>(It.IsAny<I18nItems>())).Returns(new I18nItemsMetadataModel { Locale = "es-ES", Car = new CarMetadataModel() } );

            //Act
            var result = cServiceCustom.Object.CheckCampaignModificationDtoEqualCampaignStoredData(campaignModelModificationDTO, GetCampaignSQL(), campaignCosmos);
            //Assert
            result.Should().BeTrue();

            //Arrange
            campaignModelModificationDTO = GetCampaignModelModification();
            campaignModelModificationDTO.I18NItems = new List<I18nItemsMetadataModel> { new I18nItemsMetadataModel { Locale = "es-ES" } };
            cServiceCustom = GetDefaultCampaignService();
            campaignCosmos = new Campaign()
            {
                CountrySource = "ES",
                CampaignId = "12345",
                Currency = "EUR",
                ActualStock = 1,
                I18NItems = new List<I18nItems> { new I18nItems { Locale = "es-ES"} }
            };
            _mapper.Setup(x => x.Map<CampaignModelModificationDTO>(It.IsAny<Campaign>())).Returns(campaignModelModificationDTO);
            _mapper.Setup(x => x.Map<I18nItemsMetadataModel>(It.IsAny<I18nItems>())).Returns(new I18nItemsMetadataModel { Locale = "es-ES"});

            //Act
            result = cServiceCustom.Object.CheckCampaignModificationDtoEqualCampaignStoredData(campaignModelModificationDTO, GetCampaignSQL(), campaignCosmos);
            //Assert
            result.Should().BeTrue();
        }
        [Fact]
        public void CheckCampaignModificationDtoEqualCampaignStoredData_WithNotEqualObjects_ShouldReturnTrue()
        {
            //Arrange
            var campaignModelModificationDTO = GetCampaignModelModification();
            var cServiceCustom = GetDefaultCampaignService();
            _mapper.Setup(x => x.Map<CampaignModelModificationDTO>(It.IsAny<Campaign>())).Returns(
                new CampaignModelModificationDTO()
                {
                    I18NItems = new List<I18nItemsMetadataModel>()
                    {
                        new I18nItemsMetadataModel()
                        {
                            Car = new CarMetadataModel()
                            {
                                Brand = "Ford"
                            },
                            Locale = "es-ES"
                        }
                    },
                    Location = "966"
                });
            //Act
            var result =  cServiceCustom.Object.CheckCampaignModificationDtoEqualCampaignStoredData(campaignModelModificationDTO, GetCampaignSQL(), GetCampaign());
            //Assert
            result.Should().BeFalse();
        }
        [Fact]
        public void ModifyMetadata_WithAnyException_ShouldThrowException()
        {
            //Arrange
            var cServiceCustom = GetDefaultCampaignService();
            var campaignModelModificationDTO = GetCampaignModelModification();
            cServiceCustom.Setup(x => x.UpdateCosmosCampaign(It.IsAny<CampaignModelModificationDTO>(), It.IsAny<Campaign>())).Throws<Exception>();
			//Act            
			Func<Task> act = async () => await cServiceCustom.Object.ModifyMetadataAsync(new ModifyCampaignMetadataCommand(campaignModelModificationDTO, GetCampaignSQL(), GetCampaign(), "ES"));
            //Assert
            act.Should().ThrowAsync<Exception>();

            //Arrange
            cServiceCustom = GetDefaultCampaignService();
            campaignModelModificationDTO = GetCampaignModelModification();
            cServiceCustom.Setup(x => x.UpdateSQLCampaign(It.IsAny<CampaignModelModificationDTO>(), It.IsAny<CampaignSQL>())).Throws<Exception>();
			//Act            
			act = async () => await cServiceCustom.Object.ModifyMetadataAsync(new ModifyCampaignMetadataCommand(campaignModelModificationDTO, GetCampaignSQL(), GetCampaign(), "ES"));
            //Assert
            act.Should().ThrowAsync<Exception>();
        }
        #endregion

        #region ValidateAllowPut
        [Fact]
        public void ValidateAllowPut_WithEverythingOk_ShouldReturnProcessResultOk()
        {
            //Arrange
            var validationObject = GetValidationResultObject();
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
            //Act
            var result = cServiceCustom.Object.ValidateAllowPut(new ValidateAllowPutCommand(campaignModel, GetCampaignSQL(), GetCountryDelegations(), true));
            //Assert
            result.Should().BeEquivalentTo(validationObject);
        }

        [Fact]
        public void ValidateAllowPut_WithAnyException_ShouldThrowException()
        {
            //Arrange
            var cServiceCustom = GetDefaultCampaignService();
            var campaignModel = GetCampaignModel();
            var campaignAllowModificationValidator = GetCampaignAllowModificationValidator();
            cServiceCustom.Setup(x => x.GetCampaignAllowModificationValidator(It.IsAny<CampaignModelCreationDTO>(), It.IsAny<CampaignSQL>(), It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<bool>(), It.IsAny<CampaignGroupSQL>(), It.IsAny<CampaignParentSQL>(), It.IsAny<IEnumerable<CarSQL>>(), It.IsAny<IEnumerable<CampaignSQL>>())).Throws<Exception>();
            //Act            
            Action act = () => cServiceCustom.Object.ValidateAllowPut(new ValidateAllowPutCommand(campaignModel, GetCampaignSQL(), GetCountryDelegations(), true));
            //Assert
            act.Should().Throw<Exception>();
        }
        #endregion

        #region DeleteCreateCampaign
        [Fact]
        public async Task DeleteCreateCampaign_WithEverythingOk_ShouldReturnProcessResultOk()
        {
            //Arrange
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();             

            //Act
            var result = await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);

            //Assert
            result.Should().BeEquivalentTo(campaignModel);
        }

        [Fact]
        public void DeleteCreateCampaign_WithGetByIdsThrowExceptionOrReturnNull_ShouldReturnNull()
        {
            //Arrange
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
             
            _campaignRepository.Setup(p => p.GetByIds(It.IsAny<List<int>>())).Throws<Exception>();
            //Act
            Func<Task> result = async () => await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();

            //Arrange
            campaignModel = GetCampaignModel();
            cServiceCustom = GetDefaultCampaignService();
            _campaignRepository.Setup(p => p.GetByIds(It.IsAny<List<int>>())).Returns((List<CampaignFeedImages>)null);
            //Act
            result = async () => await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public void DeleteCreateCampaign_WithGetCampaignByIdAsyncThrowExceptionOrReturnNull_ShouldReturnNull()
        {
            //Arrange
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
             
            _campaignCosmoServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).Throws<Exception>();
            //Act
            Func<Task> result = async () => await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();

            //Arrange
            campaignModel = GetCampaignModel();
            cServiceCustom = GetDefaultCampaignService();
            _campaignCosmoServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync((Campaign)null);
            //Act
            result = () => cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public void DeleteCreateCampaign_WithGetCampaignImagesThrowException_ShouldReturnNull()
        {
            //Arrange
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
             
            _imageHelper.Setup(p => p.GetCampaignImages(It.IsAny<Campaign>())).Throws<Exception>();
            //Act
            Func<Task> result = async () => await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task DeleteCreateCampaign_WithDeleteImagesFromBlobThrowExceptionOrReturnFalse_ShouldReturnNull()
        {
            //Arrange
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
             
            _imageHelper.Setup(p => p.DeleteImagesFromBlob(It.IsAny<List<Image>>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>())).Throws<Exception>();
            //Act
            var result = await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().BeNull();

            //Arrange
            campaignModel = GetCampaignModel();
            cServiceCustom = GetDefaultCampaignService();
            _imageHelper.Setup(p => p.DeleteImagesFromBlob(It.IsAny<List<Image>>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>())).ReturnsAsync(false);
            //Act
            result = await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().BeNull();
        }

        [Fact]
        public void DeleteCreateCampaign_WithDeleteCreateCampaignThrowException_ShouldReturnNull()
        {
            //Arrange
            var campaignModel = GetCampaignModel();
            var cServiceCustom = GetDefaultCampaignService();
             
            _campaignUnitOfWork.Setup(x => x.DeleteCreateCampaign(It.IsAny<CampaignData>(), It.IsAny<Campaign>(), It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<int?>(), It.IsAny<bool>())).Throws<Exception>();
            //Act
            Func<Task> result = async () => await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();

            //Arrange
            campaignModel = GetCampaignModel();
            cServiceCustom = GetDefaultCampaignService();
            _imageHelper.Setup(p => p.DeleteImagesFromBlob(It.IsAny<List<Image>>(), It.IsAny<AzureStorageConfig>(), It.IsAny<string>())).ReturnsAsync(false);
            //Act
            result = async () => await cServiceCustom.Object.DeleteCreateCampaign(_defaultCampaignCreateCommand);
            //Assert
            result.Should().ThrowAsync<Exception>();
        }
        #endregion

        private Mock<CampaignService> GetDefaultCampaignService(bool mockValidatePricing = true, bool mockValidateAllowPutPricings = true)
		{
            Mock<IBatchServiceBusSender> _batchServiceBusSender = new Mock<IBatchServiceBusSender>();
            Mock<IBatchRepository> _batchRepository = new Mock<IBatchRepository>();
            Mock<IValidator<MetadataCommand>> _campaignMetadataValidator = new Mock<IValidator<MetadataCommand>>();

            var cService = new Mock<CampaignService>(
				_campaignRepository.Object,
				_ownerRepository.Object,
				_campaignCosmoServices.Object,
				_plasmaLogger.Object,
				_mapper.Object,
				_countryDelegationRepository.Object,
				_imageHelper.Object,
				_azureStorageConfig.Object,
				_localizerFactory.Object,
				_campaignGroupRepository.Object,
				_configuration.Object,
				_connectionSettings.Object,
				_httpClientFactory.Object,
				_serviceSettings.Object,
				_campaignUnitOfWork.Object,
				_campaignGroupCountryDelegationRepository.Object,
				_countryRepository.Object,
                _batchRepository.Object,
                _batchServiceBusSender.Object,                
                _campaignValidationService.Object,
                _campaignImagesService.Object,
                _masterDataService.Object,
                _campaignValidator.Object,
                _campaignMetadataValidator.Object
                )
			{
				CallBase = true
			};

            var campaignAllowModificationValidator = GetCampaignAllowModificationValidator();

            cService.Setup(x => x.FillCosmosCampaign(It.IsAny<CampaignCreateCommand>(), It.IsAny<int>())).Returns(GetCampaign());            
            cService.Setup(x => x.FillCampaignData(It.IsAny<CampaignCreateCommand>(), It.IsAny<Campaign>(), It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<string>(), It.IsAny<string>())).Returns(GetCampaignData());
            cService.Setup(x => x.FillReturnCampaign(It.IsAny<CampaignCreateCommand>(), It.IsAny<CampaignSQL>(), It.IsAny<Campaign>())).Returns(GetCampaignModel());
            //cService.Setup(x => x.MapCampaignModelToCampaignData(_defaultCampaignCreateCommand, It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<string>())).Returns(GetCampaignData());            
            cService.Setup(x => x.FillAllPricingsData(It.IsAny<Campaign>(), It.IsAny<CampaignData>()));
            cService.Setup(x => x.UpdateSQLCampaign(It.IsAny<CampaignModelModificationDTO>(), It.IsAny<CampaignSQL>()));
            cService.Setup(x => x.UpdateCosmosCampaign(It.IsAny<CampaignModelModificationDTO>(), It.IsAny<Campaign>()));
            cService.Setup(x => x.GetCampaignAllowModificationValidator(It.IsAny<CampaignModelCreationDTO>(), It.IsAny<CampaignSQL>(), It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<bool>(), It.IsAny<CampaignGroupSQL>(), It.IsAny<CampaignParentSQL>(), It.IsAny<ICollection<CarSQL>>(), It.IsAny<IEnumerable<CampaignSQL>>())).Returns(campaignAllowModificationValidator.Object);
            cService.Setup(x => x.AllowDuplicatedGroups(It.IsAny<CountryDelegationSecurityData>())).Returns(true);

            return cService;
		}

		private static ValidationResultObject GetValidationResultObject(bool result = true)
		{
			return new ValidationResultObject()
			{
				Result = result
            };
        }

        private List<CampaignGroupCountryDelegationSQL> GetCampaignGroupCountryDelegations()
        {
            return new List<CampaignGroupCountryDelegationSQL>()
            {
                new CampaignGroupCountryDelegationSQL()
                {

                },
                new CampaignGroupCountryDelegationSQL()
                {

                }
            };
        }    

        private Campaign GetCampaign()
        {
            return new Campaign()
            {
                CountrySource = "ES",
                CampaignId = "12345",
                Currency = "EUR",
                ActualStock = 1
            };
        }

        private CampaignSQL GetCampaignSQL()
        {
            var cg = new CampaignGroupSQL()
            {
                Car = new CarSQL("-", "-", "-", "-",
                        new CampaignParentSQL()
                        {
                            Cars = new List<CarSQL> { new CarSQL("-", "-", "-", "-", new CampaignParentSQL())
                            {
                                Groups = new List<CampaignGroupSQL>()
                                {
                                    new CampaignGroupSQL()
                                }
                            }}
                        }),
                Campaigns = new List<CampaignSQL>()
                    {
                        new CampaignSQL()
                    }
            };
            var country = new CountrySQL();
            return new CampaignSQL("1234", 1, "1234",country:country, campaignGroup: cg,InfrastructureConstants.EUR)
            {                
                Id = 1                
            };
        }
        public static CampaignData GetCampaignData(int countryDelegation = 5)
        {
            var cd = new List<CountryDelegationSecurityData> { new CountryDelegationSecurityData()};
            var cgroup = new CampaignData.CampaignGroupData("OOO", false, false, "PARSKU", "b");
            var car = new CampaignData.CampaignGroupData.CarData("1.8", "config", "rojo", "negro");
            var cparent = new CampaignData.CampaignGroupData.CarData.CampaignParentData(2019, "2018-2019", "ford", "focus", "hatchback", 95, 120, "78", "manual", "petrol", "drive", "ES", "111");
            var campaign = new CampaignData(1, "countryId", "test name", 1, false, DateTime.Now, DateTime.Now, "created", true,cd, InfrastructureConstants.EUR);

            car.CampaignParent = cparent;
            cgroup.Car = car;
            campaign.CampaignGroup = cgroup;
            return campaign;
        }

        private CampaignModel GetCampaignModel()
        {
            return new CampaignModel()
            {
                Id = "123456",
                CampaignId = "123456",
                CountrySource = "ES"
            };
        }

        private CampaignModelModificationDTO GetCampaignModelModification()
        {
            return new CampaignModelModificationDTO()
            {
                I18NItems = new List<I18nItemsMetadataModel>()
				{
                    new I18nItemsMetadataModel()
					{
                        Car = new CarMetadataModel()
						{
                            Brand = "Ford"
						}
					}
				}
            };
        }

        private List<CountryDelegationSecurityData> GetCountryDelegations()
        {
            return new List<CountryDelegationSecurityData>()
            {
                new CountryDelegationSecurityData()
                {
                    Id = 1
                }
            };
        }

        private Mock<CampaignAllowModificationValidator> GetCampaignAllowModificationValidator()
        {
            var campaignAllowModificationValidator = new Mock<CampaignAllowModificationValidator>(GetCampaignModel(), new CampaignSQL(), new CampaignGroupSQL(), new CampaignParentSQL(), new List<CarSQL>(), new List<CampaignSQL>(), new List<CountryDelegationSecurityData>(), true);
            campaignAllowModificationValidator.Setup(x => x.Validate()).Returns(GetValidationResultObject());

            return campaignAllowModificationValidator;
        }
    }
}
