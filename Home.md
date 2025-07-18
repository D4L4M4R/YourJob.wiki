Tengo esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Omega.Business.Base.Enums;
using ALD.RepositoryBaseCosmosDB.Settings;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentValidation;
using ImageProcessor.Models;
using Infrastructure;
using Infrastructure.Exceptions;
using Omega.Business.Extensions;
using MarketplaceCommunicator;
using MarketplaceCommunicator.Helpers;
using MasterDataCosmosDBService.Exceptions;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Localization;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Omega.Business.Models.Campaign;
using RepositoryCosmosDB.Models;
using ServicesSQLServer.CampaignUnitOfWork;
using ServicesSQLServer.Helpers;
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Net.Http;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using RepositorySQLServer.Repositories;
using Ald.Omega.Dispatcher.Domain.Helpers;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.MasterDataServices;
using Omega.Business.Validation;
using Ald.Omega.Dispatcher.Application.Bases;
using Omega.Business;
using Ald.Omega.Dispatcher.Application.Mappings;
using Omega.Business.Models.Campaign.Creation;
using Infraestructure.Enums;
using Ald.Omega.Dispatcher.Domain.CampaignService;
using System.Diagnostics.CodeAnalysis;
using System.Collections;

[assembly: InternalsVisibleTo("XUnitTestPlasma2API")]
[assembly: InternalsVisibleTo("Plasma2API.Services.Test")]
namespace Ald.Omega.Dispatcher.Application.Campaigns
{
    /// <summary>
    /// Business operations for campaigns
    /// </summary>
    public partial class CampaignService : CampaignServiceBase, ICampaignService
    {
        /// <summary>
        /// SQL Owner repository
        /// </summary>
        private readonly IOwnerRepository _ownerRepository;
        /// <summary>
        /// SQL country delegation repository
        /// </summary>
        private readonly ICountryDelegationRepository _countryDelegationRepository;
        /// <summary>
        /// Campaign CosmosDB Services
        /// </summary>
        private readonly ICampaignCosmosDBServices _campaignCosmoServices;
        /// <summary>
        /// Automapper
        /// </summary>
        private readonly IMapper _mapper;
        /// <summary>
        /// Image helper
        /// </summary>
        private readonly IImageHelper _imageHelper;
        /// <summary>
        /// Campaign Group Repository
        /// </summary>
        private readonly ICampaignGroupRepository _campaignGroupRepository;
        /// <summary>
        /// Azure storage Config
        /// </summary>
        private readonly AzureStorageConfig _azureStorageConfig;
        /// <summary>
        /// Http Client Factory
        /// </summary>
        private readonly IHttpClientFactory _httpClientFactory;
        /// <summary>
        /// Service Settings
        /// </summary>
        protected readonly ServiceSettings _serviceSettings;
        /// <summary>
        /// configuration
        /// </summary>
        private readonly IConfiguration configuration;
        /// <summary>
        /// CosmosConnectionSettings
        /// </summary>
        private readonly IOptionsSnapshot<CosmosConnectionSettings> _connectionSettings;
        /// <summary>
        /// ICampaignUnitOfWork
        /// </summary>
        private readonly ICampaignUnitOfWork _campaignUnitOfWork;
        /// <summary>
        /// ICampaignGroupCountryDelegationRepository
        /// </summary>
        private readonly ICampaignGroupCountryDelegationRepository _campaignGroupCountryDelegationRepository;
        /// <summary>
        /// Country repository
        /// </summary>
        private readonly ICountryRepository _countryRepository;
        /// <summary>
        /// To check if its the last one
        /// </summary>
        private readonly IBatchRepository _batchRepository;
        /// <summary>
        /// To send message to the sb
        /// </summary>
        private readonly IBatchServiceBusSender _batchServiceBusSender;
        /// <summary>
        /// Metadata command fluent validator 
        /// </summary>        
        private readonly IValidator<MetadataCommand> _campaignMetadataValidator;
        /// <summary>
        /// CampaignCreateCommand fluent validator 
        /// </summary>
        private readonly IValidator<CampaignCreateCommand> _campaignValidator;
        /// <summary>
        /// Campaign Validation Service
        /// </summary>
        private readonly ICampaignValidationService _campaignValidationService;
        /// <summary>
        /// Campaign images service
        /// </summary>
        private readonly ICampaignImagesService _campaignImagesService;
        /// <summary>
        /// MasterData Service
        /// </summary>
        private readonly IMasterDataService _masterDataService;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="campaignRepository"></param>
        /// <param name="ownerRepository"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="mapper"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="imageHelper"></param>
        /// <param name="azureStorageConfig"></param>
        /// <param name="localizerFactory"></param>
        /// <param name="campaignGroupRepository"></param>
        /// <param name="configuration"></param>
        /// <param name="connectionSettings"></param>
        /// <param name="httpClientFactory"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="campaignUnitOfWork"></param>
        /// <param name="campaignGroupCountryDelegationRepository"></param>
        /// <param name="countryRepository"></param>
        /// <param name="batchRepository"></param>
        /// <param name="batchServiceBusSender"></param>        
        /// <param name="campaignValidationService"></param>   
        /// <param name="campaignImagesService"></param>   
        /// <param name="masterDataService"></param>   
        /// <param name="campaignValidator"></param> 
        /// <param name="campaignMetadataValidator"></param> 
        public CampaignService(ICampaignRepository campaignRepository,
            IOwnerRepository ownerRepository,
            ICampaignCosmosDBServices campaignCosmosDBServices,
            Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger,
            IMapper mapper,
            ICountryDelegationRepository countryDelegationRepository,
            IImageHelper imageHelper,
            IOptions<AzureStorageConfig> azureStorageConfig,
            IStringLocalizerFactory localizerFactory,
            ICampaignGroupRepository campaignGroupRepository,
            IConfiguration configuration,
            IOptionsSnapshot<CosmosConnectionSettings> connectionSettings,
            IHttpClientFactory httpClientFactory,
            IOptions<ServiceSettings> serviceSettings,
            ICampaignUnitOfWork campaignUnitOfWork,
            ICampaignGroupCountryDelegationRepository campaignGroupCountryDelegationRepository,
            ICountryRepository countryRepository,
            IBatchRepository batchRepository,
            IBatchServiceBusSender batchServiceBusSender,
            ICampaignValidationService campaignValidationService,
            ICampaignImagesService campaignImagesService,
            IMasterDataService masterDataService,
            IValidator<CampaignCreateCommand> campaignValidator,
            IValidator<MetadataCommand> campaignMetadataValidator
            ) : base(campaignRepository, plasmaLogger)
        {
            _ownerRepository = ownerRepository;
            _campaignCosmoServices = campaignCosmosDBServices;
            _mapper = mapper;
            _countryDelegationRepository = countryDelegationRepository;
            _azureStorageConfig = azureStorageConfig.Value;
            _imageHelper = imageHelper;
            _campaignGroupRepository = campaignGroupRepository;
            this.configuration = configuration;
            _connectionSettings = connectionSettings;
            _httpClientFactory = httpClientFactory;
            _serviceSettings = serviceSettings.Value;
            _campaignUnitOfWork = campaignUnitOfWork;
            _campaignGroupCountryDelegationRepository = campaignGroupCountryDelegationRepository;
            _countryRepository = countryRepository;
            _batchRepository = batchRepository;
            _batchServiceBusSender = batchServiceBusSender;
            _campaignValidationService = campaignValidationService;
            _campaignImagesService = campaignImagesService;
            _masterDataService = masterDataService;
            _campaignValidator = campaignValidator;
            _campaignMetadataValidator = campaignMetadataValidator;
        }

        /// <summary>
        /// Return a campaign if it exists for the country and id received
        /// Used in Controller GetCampaign, PutCampaign, Patch and delete
        /// </summary>
        /// <param name="id">Id of the campaign</param>
        /// <param name="owner">Locale of the campaign</param>
        /// <param name="countrySource">Country</param>
        /// <param name="draft"></param>
        /// <param name="idType"></param>
        /// <param name="includeImages"></param>
        /// <param name="includePricings"></param>
        /// <param name="includeParentGroups"></param>
        /// <param name="includeGroupCampaigns"></param>
        /// <param name="includeCarmarketplace"></param>
        /// <returns>CampaignSQL or null</returns>
        public CampaignSQL GetCampaignById(string id, string owner, string countrySource, bool draft, IdType idType, bool includeImages = true, bool includePricings = true, bool includeParentGroups = false, bool includeGroupCampaigns = false, bool includeCarmarketplace = false)
        {
            CampaignSQL campaignSQL;
            try
            {
                campaignSQL = _campaignRepository.GetByIds(id, idType, draft, owner, countrySource, includeImages, includePricings, includeParentGroups, includeGroupCampaigns, includeCarmarketplace);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(id, LogCodes.Error, errorDescription: $"Error GetCampaignById by {id}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return null;
            }
            return campaignSQL;
        }
        /// <summary>
        /// Return a campaign if it exists for the country and id received
        /// Used in Controller GetCampaign, PutCampaign, Patch and delete
        /// </summary>
        /// <param name="id">Id of the campaign</param>
        /// <param name="owner">Locale of the campaign</param>
        /// <param name="countrySource">Country</param>
        /// <param name="draft"></param>
        /// <param name="idType"></param>       
        /// <returns>CampaignSQL or null</returns>
        public SimplyCampaignSQL GetSimplyCampaignById(string id, string owner, string countrySource, bool draft, IdType idType)
        {
            SimplyCampaignSQL simplyCampaignSQL;
            try
            {
                simplyCampaignSQL = _campaignRepository.GetSimplyCampaignById(id, idType, draft, owner, countrySource);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(id, LogCodes.Error, errorDescription: $"Error GetCampaignById by {id}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return null;
            }
            return simplyCampaignSQL;
        }

        /// <summary>
        /// Return a campaign if it exists for the country and id received
        /// Used in Controller GetCampaign, PutCampaign, Patch and delete
        /// </summary>
        /// <param name="id">Id of the campaign</param>
        /// <param name="owner">Locale of the campaign</param>
        /// <param name="countrySource">Country</param>
        /// <param name="draft"></param>
        /// <param name="idType"></param>       
        /// <returns>CampaignSQL or null</returns>
        public CampaignDetailSQL GetCampaignDetailById(string id, string owner, string countrySource, bool draft, IdType idType)
        {
            CampaignDetailSQL simplyCampaignSQL;
            try
            {
                simplyCampaignSQL = _campaignRepository.CampaignDetailById(id, idType, draft, owner, countrySource);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(id, LogCodes.Error, errorDescription: $"Error GetCampaignById by {id}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return null;
            }
            return simplyCampaignSQL;
        }
        /// <summary>
        /// Return a campaign if it exists for the country and id received
        /// </summary>
        /// <param name="id">Id of the campaign</param>
        /// <param name="countryCode">Country Code of the campaign</param>
        /// <returns>CampaignSQL or null</returns>
        public CampaignSQL GetCountryCampaign(string id, string countryCode)
        {
            if (string.IsNullOrEmpty(id))
            {
                throw new ArgumentException($"'{nameof(id)}' cannot be null or empty", nameof(id));
            }

            if (countryCode != cInternationalCountry)
            {
                if (string.IsNullOrWhiteSpace(countryCode))
                {
                    return null;
                }
                OwnerSQL owner = null;
                try
                {
                    owner = _ownerRepository.GetOwnerByCountryCode(countryCode).GetAwaiter().GetResult();
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(id, LogCodes.Error, errorDescription: $"Error GetOwnerByCountryCode by {countryCode}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                }
                if (owner == null || owner.CountryDelegations == null)
                {
                    return null;
                }
            }
            CampaignSQL campaignSQL = null;
            try
            {
                campaignSQL = _campaignRepository.GetByOmegaId(id);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(id, LogCodes.Error, errorDescription: $"Error GetCountryCampaign by {id}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return null;
            }
            return campaignSQL;
        }

        /// <summary>
        /// Create a new campaign from country
        /// </summary>
        /// <param name="command"></param>
        /// <returns></returns>
        public async Task<(CampaignModel, Dictionary<string, List<int>>)> CreateCampaignAsync(CampaignCreateCommand command)
        {
            if (!(command.CampaignCreationData.CountryDelegations?.Any() ?? false))
            {
                throw new ArgumentNullException(nameof(command.CampaignCreationData.CountryDelegations));
            }

            CampaignModel returnCampaign = null;
            CampaignData campaignData = null;
            Campaign campaignCosmos = null;
            Campaign campaignCosmosCreated = null;
            CampaignSQL campaignSQL;
            Dictionary<string, List<int>> operationIds = null;

            var campaignIdLog = command.CountrySource + " " + command.CampaignId;
            var receivedJson = JsonConvert.SerializeObject(command);

            _plasmaLogger.WriteLog(campaignIdLog, LogCodes.CampaignReceived, receivedjson: receivedJson);

            var countryDelegations = command.CampaignCreationData.CountryDelegations;
            var mainCountryDelegation = countryDelegations.FirstOrDefault();

            if (mainCountryDelegation != null)
            {
                bool allowDuplicatedGroups = AllowDuplicatedGroups(mainCountryDelegation);

                //Configure Cosmos campaign
                campaignCosmos = FillCosmosCampaign(command, mainCountryDelegation.Id);

                //Configure SQL campaign
                campaignData = FillCampaignData(command, campaignCosmos, countryDelegations, command.CampaignCreationData.OwnerClaim);

                //Insert campaign into SQL
                (campaignSQL, operationIds) = CreateCampaignSQL(campaignData, countryDelegations, command, allowDuplicatedGroups, command.CampaignCreationData.BatchId);

                //Insert campaign into Cosmos				
                campaignCosmosCreated = await CreateCampaignCosmosAsync(command, campaignSQL, campaignCosmos);

                //Configure return model campaign
                returnCampaign = FillReturnCampaign(command, campaignSQL, campaignCosmosCreated);

                _plasmaLogger.WriteLog(campaignData.Id.ToString(), LogCodes.OmegaFinishedProcessingNewCampaign, receivedjson: receivedJson);
            }

            return (returnCampaign, operationIds);
        }

        /// <summary>
        /// Fill in the campaign model to return it
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="campaignSQL"></param>
        /// <param name="campaignCosmosCreated"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        internal protected virtual CampaignModel FillReturnCampaign(CampaignCreateCommand campaignCreateCommand, CampaignSQL campaignSQL, Campaign campaignCosmosCreated)
        {
            if (campaignCreateCommand is null)
            {
                throw new ArgumentNullException(nameof(campaignCreateCommand));
            }

            if (campaignSQL?.CampaignGroup?.CampaignGroupCountryDelegation == null)
            {
                throw new ArgumentNullException(nameof(campaignSQL));
            }

            if (campaignCosmosCreated is null)
            {
                throw new ArgumentNullException(nameof(campaignCosmosCreated));
            }

            CampaignModel returnCampaign;
            var campaignIdLog = campaignCreateCommand.CountrySource + " " + campaignCreateCommand.CampaignId;
            var receivedJson = campaignCreateCommand != null ? JsonConvert.SerializeObject(campaignCreateCommand) : null;

            // Mapping
            try
            {
                returnCampaign = _mapper.Map<Campaign, CampaignModel>(campaignCosmosCreated);
            }
            catch (AutoMapperMappingException ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Automapper : Error mapping campaign " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping campaign " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            try
            {
                returnCampaign.CampaignGroupId = campaignSQL.CampaignGroup.Id.ToString();
                returnCampaign.CampaignParentId = campaignSQL.CampaignGroup?.Car?.CampaignParent?.SKU;
                returnCampaign.CampaignStatus = campaignSQL.ValidationStatus;

                DateTime dtAux = new DateTime(campaignSQL.CreationDate.Year, campaignSQL.CreationDate.Month, campaignSQL.CreationDate.Day, campaignSQL.CreationDate.Hour, campaignSQL.CreationDate.Minute, campaignSQL.CreationDate.Second, 0, DateTimeKind.Utc);
                string stringDate = dtAux.ToString("o");
                returnCampaign.CreationDate = stringDate;

            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error filling returned campaign. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            return returnCampaign;
        }

        /// <summary>
        /// Create the campaign in SQL
        /// </summary>
        /// <param name="campaignData"></param>
        /// <param name="countryDelegations"></param>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="allowDuplicatedGroups"></param>
        /// <param name="batchId"></param>
        /// <returns></returns>
        protected internal virtual (CampaignSQL, Dictionary<string, List<int>>) CreateCampaignSQL(CampaignData campaignData, List<CountryDelegationSecurityData> countryDelegations, CampaignCreateCommand campaignCreateCommand, bool allowDuplicatedGroups, int? batchId = null)
        {
            CampaignSQL result = null;
            CampaignGroupExist campaignGroupExist = null;
            Dictionary<string, List<int>> operationIds;
            if (campaignData is null)
            {
                throw new ArgumentNullException(nameof(campaignData));
            }

            if (campaignCreateCommand is null)
            {
                throw new ArgumentNullException(nameof(campaignCreateCommand));
            }

            bool released = false;
            ResultObject groupExists = new ResultObject() { Result = false };
            SemaphoreSlim mutexControlGroup = SelectMutex(campaignCreateCommand.CountrySource);
            mutexControlGroup.Wait();
            Debug.WriteLine("--------->Group lock start " + DateTime.Now.ToString() + " " + Thread.CurrentThread.Name + " " + campaignCreateCommand.CountrySource);
            try
            {
                //If it's not allowed duplicated group, try to get the existing one - from the same marketplace if its Amz
                if (!allowDuplicatedGroups)
                {
                    campaignGroupExist = _campaignRepository.GetCampaignGroupByGroup(campaignData.CampaignGroup, campaignCreateCommand.CountrySource);
                }
            }
            catch (Exception)
            {
                mutexControlGroup.Release();
                var error = new Dictionary<string, string>
                {
                    { nameof(campaignCreateCommand), $"Error getting the group by ASIN of campaign {campaignData?.CampaignCountryId}." }
                };

                throw new CampaignGroupValidationException($"Error getting the group by ASIN of campaign {campaignData.CampaignCountryId}.")
                {
                    ResultObject = new ResultObject()
                    {
                        Description = $"Error getting the group by ASIN of campaign {campaignData.CampaignCountryId}.",
                        Result = false,
                        ErrorDescription = error
                    }
                };
            }

            try
            {
                if (campaignGroupExist != null)
                {
                    //If a group exists, release the mutex because next campaign will use it
                    MutexHelper.CleanMutex(released, mutexControlGroup);
                    released = true;

                    // ** If the status of the group isn't 'Deprecated', validate if campaign OSIN is equal to any campaign in the group **
                    // Deprecated is all the campaigns of the group are cancelled
                    if (campaignGroupExist.CampaignsActive)
                    {
                        throw new CampaignGroupValidationException($"Campaign group already exists {campaignData.CampaignCountryId}.")
                        {
                            ResultObject = new ResultObject()
                            {
                                Description = $"Campaign group already exists {campaignData.CampaignCountryId}.",
                                Result = false,
                                ErrorDescription = new Dictionary<string, string>() { { "CampaignGroup", "Campaign group already exists and some campaign is still 'alive'" } }
                            }
                        };
                    }
                    groupExists.Result = true;
                }
                // Save campaign and group if exists 
                (result, operationIds) = _campaignRepository.AddWithEvolution(campaignData, campaignCreateCommand.CountrySource, groupExists.Result, allowDuplicatedGroups: allowDuplicatedGroups, batchId: batchId);
            }
            catch (Exception ex)
            {
                var logCodes = LogCodes.Error;
                //With this type isn't an error. It's a validation alert
                if (ex is ArgumentException || ex is CampaignGroupValidationException || ex is CampaignOSINValidationException || ex is CampaignPricingsValidationException)
                {
                    logCodes = LogCodes.CampaignValidation;
                }
                _plasmaLogger.WriteLog(campaignCreateCommand?.CampaignId, logCodes, receivedjson: campaignCreateCommand != null ? JsonConvert.SerializeObject(campaignCreateCommand) : null, errorDescription: ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            finally
            {
                //Clean the mutex always
                MutexHelper.CleanMutex(released, mutexControlGroup);
            }
            return (result, operationIds);
        }
        /// <summary>
        /// Select a mutex throug the country source, if it doesn't exist, take default
        /// </summary>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        protected internal virtual SemaphoreSlim SelectMutex(string countrySource)
        {
            SemaphoreSlim mutexControlGroup = null;
            try
            {
                mutexControlGroup = MutexHelper.availableMutexes[countrySource];
            }
            catch
            {
                mutexControlGroup = MutexHelper.availableMutexes[CountryCodeEnum.Other.ToString()];
            }
            if (mutexControlGroup == null)
            {
                mutexControlGroup = MutexHelper.availableMutexes[CountryCodeEnum.Other.ToString()];
            }

            return mutexControlGroup;
        }

        /// <summary>
        /// Create the campaign in CosmosDB
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="campaignSQL"></param>
        /// <param name="campaignCosmos"></param>
        /// <returns></returns>
        protected internal virtual async Task<Campaign> CreateCampaignCosmosAsync(CampaignCreateCommand campaignCreateCommand, CampaignSQL campaignSQL, Campaign campaignCosmos)
        {
            Campaign campaignCosmosCreated = null;
            var campaignIdLog = campaignCreateCommand.CountrySource + " " + campaignCreateCommand.CampaignId;
            var receivedJson = JsonConvert.SerializeObject(campaignCreateCommand);

            try
            {
                campaignCosmosCreated = await _campaignCosmoServices.CreateCampaignIfNotExistAsync(campaignCosmos, campaignSQL.OmegaId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error creating campaign if not exist. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            if (campaignCosmosCreated == null)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, "", errorDescription: "There was an error creating the campaign in Cosmos.");
                throw new Exception("Error creating campaign");
            }

            return campaignCosmosCreated;
        }

        /// <summary>
        /// Fill in the campaign to store it in SQL
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="campaignCosmos"></param>
        /// <param name="countryDelegations"></param>
        /// <param name="ownerCountryCode"></param>
        /// <param name="omegaId"></param>
        /// <returns></returns>
        internal protected virtual CampaignData FillCampaignData(CampaignCreateCommand campaignCreateCommand, Campaign campaignCosmos, List<CountryDelegationSecurityData> countryDelegations, string ownerCountryCode, string omegaId = "")
        {
            CampaignData campaignData;
            var campaignIdLog = campaignCreateCommand.CountrySource + " " + campaignCreateCommand.CampaignId;
            var receivedJson = campaignCreateCommand != null ? JsonConvert.SerializeObject(campaignCreateCommand) : null;

            try
            {
                campaignData = new CampaignMapping().CampaignModelToCampaignData(campaignCreateCommand, countryDelegations);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error mapping campaign in fill campaignSQL. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            if (string.IsNullOrWhiteSpace(omegaId))
                campaignData.OmegaId = Guid.NewGuid().ToString();
            else
                campaignData.OmegaId = omegaId;

            campaignData.OwnerCode = ownerCountryCode;
            campaignData.CountrySource = campaignCreateCommand.CountrySource;
            FillAllStockCampaignData(campaignData, campaignCosmos);

            var currentTime = DateTime.Now.ToUniversalTime();
            campaignData.CreationDate = new DateTime(currentTime.Year, currentTime.Month, currentTime.Day, currentTime.Hour, currentTime.Minute, currentTime.Second);
            try
            {
                _campaignImagesService.FillAllImagesData(campaignCosmos, campaignData);
                FillAllPricingsData(campaignCosmos, campaignData);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error mapping campaign images and pricings in fill campaignSQL. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            return campaignData;
        }

        /// <summary>
        /// Fill in the campaign to store in CosmosDB
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        internal protected virtual Campaign FillCosmosCampaign(CampaignCreateCommand campaignCreateCommand, int countryDelegationId)
        {
            Campaign campaignCosmos = new Campaign();
            var campaignIdLog = campaignCreateCommand.CountrySource + " " + campaignCreateCommand.CampaignId;
            var receivedJson = campaignCreateCommand != null ? JsonConvert.SerializeObject(campaignCreateCommand) : null;

            // Mapping
            try
            {
                campaignCosmos = MapCommandToCosmos(campaignCreateCommand);
            }
            catch (AutoMapperMappingException ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Automapper : Error mapping campaign " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping campaign " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            try
            {
                campaignCosmos.CountryDelegationId = countryDelegationId.ToString();
                _campaignCosmoServices.AddCreateDataForAllImagesFromCampaign(campaignCosmos);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: "Error in fill Cosmos campaign. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            return campaignCosmos;
        }

        /// <summary>
        /// Map CampaignCreateCommand to cosmos Campaign
        /// </summary>
        /// <param name="campaignCreateCommand"></param>        
        internal protected virtual Campaign MapCommandToCosmos(CampaignCreateCommand campaignCreateCommand)
        {
            if (campaignCreateCommand == null)
            {
                throw new ArgumentNullException(nameof(CampaignCreateCommand));
            }

            if (campaignCreateCommand?.Metadata == null)
            {
                throw new ArgumentNullException("Metadata cannot be null");
            }

            if (campaignCreateCommand?.Metadata?.Vehicle == null)
            {
                throw new ArgumentNullException("Vehicle cannot be null");
            }

            DateTime launchDateParsed = DateTime.MinValue;
            DateTime dueDateParsed = DateTime.MinValue;
            DateTime dateParsed = DateTime.MinValue;

            Campaign campaignCosmos = new Campaign();

            campaignCosmos.LaunchDate = !string.IsNullOrEmpty(campaignCreateCommand.Dates.LaunchDate) && DateTime.TryParse(campaignCreateCommand.Dates.LaunchDate, out launchDateParsed) ? launchDateParsed : new Nullable<DateTime>();
            campaignCosmos.DueDate = !string.IsNullOrEmpty(campaignCreateCommand.Dates.DueDate) && DateTime.TryParse(campaignCreateCommand.Dates.DueDate, out dueDateParsed) ? dueDateParsed : new Nullable<DateTime>();
            campaignCosmos.InitialStock = campaignCreateCommand.Stock.InitialStock;
            campaignCosmos.ActualStock = campaignCreateCommand.Stock.ActualStock;
            campaignCosmos.CampaignId = campaignCreateCommand.CampaignId;
            campaignCosmos.CountrySource = campaignCreateCommand.CountrySource;
            campaignCosmos.Currency = campaignCreateCommand.Metadata?.Currency;
            campaignCosmos.FirstRegistrationDate = !string.IsNullOrEmpty(campaignCreateCommand.Metadata?.FirstRegistrationDate) && DateTime.TryParse(campaignCreateCommand.Metadata?.FirstRegistrationDate, out dateParsed) ? dateParsed : new Nullable<DateTime>();
            campaignCosmos.PartnerBrand = campaignCreateCommand.Metadata?.PartnerBrand;
            campaignCosmos.PartnerLogo = campaignCreateCommand.Metadata?.PartnerLogo;
            campaignCosmos.MarketplaceId = campaignCreateCommand.MarketplaceId;
            campaignCosmos.SecondaryMarketplaces = campaignCreateCommand.SecondaryMarketplaces;
            campaignCosmos.Vat = campaignCreateCommand.Metadata?.Vat;
            campaignCosmos.ConditionType = campaignCreateCommand.Metadata?.ConditionType;
            campaignCosmos.Mileage = campaignCreateCommand.Metadata?.Mileage;
            campaignCosmos.MileageUnitOfMeasure = campaignCreateCommand.Metadata?.MileageUnitOfMeasure;
            campaignCosmos.PreviousOwnerCount = campaignCreateCommand.Metadata?.PreviousOwnerCount;
            campaignCosmos.YearFirstRegistration = campaignCreateCommand.Metadata?.YearFirstRegistration;
            campaignCosmos.CountrySource = campaignCreateCommand.CountrySource;
            campaignCosmos.DefaultPricingId = campaignCreateCommand.Pricings.DefaultPricingId;
            campaignCosmos.SubconditionType = campaignCreateCommand.Metadata?.SubconditionType;
            campaignCosmos.Location = campaignCreateCommand.Metadata?.Location;
            campaignCosmos.Category = campaignCreateCommand.Metadata?.Category;
            campaignCosmos.WarrantyDuration = campaignCreateCommand.Metadata?.WarrantyDuration;
            campaignCosmos.WarrantyDurationUnitOfMeasure = campaignCreateCommand.Metadata?.WarrantyDurationUnitOfMeasure;
            campaignCosmos.Draft = campaignCreateCommand.Draft ?? false;
            // I18nItems           
            List<I18nItems> i18NItems = new List<I18nItems>();
            var i18nItems = new I18nItems()
            {
                Car = new Car(),
                ConditionNote = campaignCreateCommand.Metadata?.ConditionNote,
                Description = campaignCreateCommand.Metadata?.Description,
                LegalNotice = campaignCreateCommand.Metadata?.LegalNotice,
                Locale = campaignCreateCommand.Metadata?.Locale,
                Title = campaignCreateCommand.Metadata?.Title,
                Type = campaignCreateCommand.Metadata?.VehicleType
            };

            //FinancialInfo
            if ((campaignCreateCommand.Metadata?.FinancialInfo != null))
            {
                i18nItems.FinancialInfo = new FinancialInfo()
                {
                    ExcessMileageRate = campaignCreateCommand.Metadata?.FinancialInfo.ExcessMileageRate,
                    FinancialInstitution = campaignCreateCommand.Metadata?.FinancialInfo.FinancialInstitution,
                    OneTimeCharges = campaignCreateCommand.Metadata?.FinancialInfo.OneTimeCharges,
                    SmallPrint = campaignCreateCommand.Metadata?.FinancialInfo.SmallPrint,
                    TotalListPrice = campaignCreateCommand.Metadata?.FinancialInfo.TotalListPrice,
                    TypeOfFinancing = campaignCreateCommand.Metadata?.FinancialInfo.TypeOfFinancing,
                    UnderMileageRate = campaignCreateCommand.Metadata?.FinancialInfo.UnderMileageRate

                };
            }
            i18NItems.Add(i18nItems);

            // Car
            var vehicleCosmos = i18NItems.First().Car;
            vehicleCosmos.Acceleration = campaignCreateCommand.Metadata?.Vehicle?.Acceleration;
            vehicleCosmos.AccelerationUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.AccelerationUnitOfMeasure;


            vehicleCosmos.BodyStyle = campaignCreateCommand.Metadata?.Vehicle?.BodyStyle;
            vehicleCosmos.Brand = campaignCreateCommand.Metadata?.Vehicle?.Brand;
            vehicleCosmos.BulletPoints = campaignCreateCommand.Metadata?.Vehicle?.BulletPoints;
            vehicleCosmos.ColorName = campaignCreateCommand.Metadata?.Vehicle?.ColorName;
            vehicleCosmos.ColorMap = campaignCreateCommand.Metadata?.Vehicle?.ColorMap;
            vehicleCosmos.Configuration = campaignCreateCommand.Metadata?.Vehicle?.Configuration;
            vehicleCosmos.CO2Emission = campaignCreateCommand.Metadata.Vehicle?.CO2Emission;
            vehicleCosmos.CO2EmissionUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.CO2EmissionUnitOfMeasure;
            vehicleCosmos.DriveSystem = campaignCreateCommand.Metadata?.Vehicle?.DriveSystem;
            vehicleCosmos.EngineDisplacement = campaignCreateCommand.Metadata?.Vehicle?.EngineDisplacement;
            vehicleCosmos.EngineDisplacementUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.EngineDisplacementUnitOfMeasure;
            vehicleCosmos.EngineType = campaignCreateCommand.Metadata?.Vehicle?.EngineType;
            vehicleCosmos.EnvironmentalDescription = campaignCreateCommand.Metadata?.Vehicle?.EnvironmentalDescription;
            vehicleCosmos.FuelCapacity = campaignCreateCommand.Metadata?.Vehicle?.FuelCapacity;
            vehicleCosmos.FuelCapacityUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.FuelCapacityUnitOfMeasure;
            vehicleCosmos.FuelEconomyCity = campaignCreateCommand.Metadata?.Vehicle?.FuelEconomyCity;
            vehicleCosmos.FuelEconomyCityUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.FuelEconomyCityUnitOfMeasure;
            vehicleCosmos.FuelEconomyHighway = campaignCreateCommand.Metadata?.Vehicle?.FuelEconomyHighway;
            vehicleCosmos.FuelEconomyHighwayUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.FuelEconomyHighwayUnitOfMeasure;
            vehicleCosmos.FuelEconomyCombined = campaignCreateCommand.Metadata.Vehicle?.FuelEconomyCombined;
            vehicleCosmos.FuelEconomyCombinedUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.FuelEconomyCombinedUnitOfMeasure;
            vehicleCosmos.FuelType = campaignCreateCommand.Metadata?.Vehicle?.FuelType;
            vehicleCosmos.GenericKeywords = campaignCreateCommand.Metadata?.Vehicle?.GenericKeywords;
            vehicleCosmos.IncludedFeature = campaignCreateCommand.Metadata?.Vehicle?.IncludedFeature;
            vehicleCosmos.Indications = campaignCreateCommand.Metadata?.Vehicle?.Indications;
            vehicleCosmos.InsuranceGroup = campaignCreateCommand.Metadata?.Vehicle?.InsuranceGroup;
            vehicleCosmos.InteriorColor = campaignCreateCommand.Metadata?.Vehicle?.InteriorColor;
            vehicleCosmos.InteriorColorName = campaignCreateCommand.Metadata?.Vehicle?.InteriorColorName;
            vehicleCosmos.ItemDimensionsUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.ItemDimensionsUnitOfMeasure;
            vehicleCosmos.ItemWeightUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.ItemWeightUnitOfMeasure;
            vehicleCosmos.ItemHeight = campaignCreateCommand.Metadata.Vehicle?.ItemHeight;
            vehicleCosmos.ItemLength = campaignCreateCommand.Metadata.Vehicle?.ItemLength;
            vehicleCosmos.ItemWidth = campaignCreateCommand.Metadata.Vehicle?.ItemWidth;
            vehicleCosmos.ItemWeight = campaignCreateCommand.Metadata.Vehicle?.ItemWeight;
            vehicleCosmos.MaximumCompatibleNumberSeats = campaignCreateCommand.Metadata.Vehicle?.MaximumCompatibleNumberSeats;
            vehicleCosmos.MaximumHorsepower = campaignCreateCommand.Metadata.Vehicle?.MaximumHorsepower ?? 0;
            vehicleCosmos.MaximumHorsepowerUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.MaximumHorsepowerUnitOfMeasure;
            vehicleCosmos.MaximumOperatingDistance = campaignCreateCommand.Metadata?.Vehicle?.MaximumOperatingDistance;
            vehicleCosmos.MaximumOutputPower = campaignCreateCommand.Metadata?.Vehicle?.MaximumOutputPower;
            vehicleCosmos.MaximumSpeedUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.MaximumSpeedUnitOfMeasure;
            vehicleCosmos.Model = campaignCreateCommand.Metadata?.Vehicle?.Model;
            vehicleCosmos.ModelName = campaignCreateCommand.Metadata?.Vehicle?.ModelName;
            vehicleCosmos.ModelYearRange = campaignCreateCommand.Metadata?.Vehicle?.ModelYearRange;
            vehicleCosmos.NumberOfDoors = campaignCreateCommand.Metadata.Vehicle?.NumberOfDoors;
            vehicleCosmos.PaymentSchedule = campaignCreateCommand.Metadata?.Vehicle?.PaymentSchedule;
            vehicleCosmos.SeatMaterial = campaignCreateCommand.Metadata?.Vehicle?.SeatMaterial;
            vehicleCosmos.SpecialFeatures = campaignCreateCommand.Metadata?.Vehicle?.SpecialFeatures;
            vehicleCosmos.StorageVolume = campaignCreateCommand.Metadata?.Vehicle?.StorageVolume;
            vehicleCosmos.StorageVolumeUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.StorageVolumeUnitOfMeasure;
            vehicleCosmos.TireType = campaignCreateCommand.Metadata?.Vehicle?.TireType;
            vehicleCosmos.TransmissionType = campaignCreateCommand.Metadata?.Vehicle?.TransmissionType;
            vehicleCosmos.Wheels = campaignCreateCommand.Metadata?.Vehicle?.Wheels;
            vehicleCosmos.WheelMaterial = campaignCreateCommand.Metadata?.Vehicle?.WheelMaterial;
            vehicleCosmos.WheelBase = campaignCreateCommand.Metadata?.Vehicle?.WheelBase;
            vehicleCosmos.WheelBaseUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.WheelBaseUnitOfMeasure;
            vehicleCosmos.Year = campaignCreateCommand.Metadata.Vehicle?.Year ?? 0;
            vehicleCosmos.EuEnergyLabelEfficiencyClass = campaignCreateCommand.Metadata?.Vehicle?.EuEnergyLabelEfficiencyClass;
            vehicleCosmos.PartNumber = campaignCreateCommand.Metadata?.Vehicle?.PartNumber;
            vehicleCosmos.ProductTaxCode = campaignCreateCommand.Metadata?.Vehicle?.ProductTaxCode;
            vehicleCosmos.MaximumSpeed = campaignCreateCommand.Metadata?.Vehicle?.MaximumSpeed;
            vehicleCosmos.MultimediaFunctionality = campaignCreateCommand.Metadata?.MultimediaFunctionality;

            //VehicleSKU
            if (campaignCreateCommand.Metadata?.Vehicle?.VehicleSKU != null)
            {
                vehicleCosmos.VehicleSKU = new VehicleSKU()
                {
                    PlateNumber = campaignCreateCommand.Metadata?.Vehicle?.VehicleSKU.PlateNumber,
                    VehicleId = campaignCreateCommand.Metadata?.Vehicle?.VehicleSKU.VehicleId,
                    Vin = campaignCreateCommand.Metadata?.Vehicle?.VehicleSKU.Vin
                };
            }

            //Pricings   
            if (campaignCreateCommand?.Pricings?.Pricings?.Any() ?? false)
            {
                var pricings = new List<Pricing>();
                campaignCosmos.Pricings = new List<Pricing>();
                foreach (var pricingCampaignCommand in campaignCreateCommand.Pricings.Pricings)
                {
                    List<ServiceRates> serviceRatesCosmos = null;
                    if (pricingCampaignCommand?.ServiceRates?.Any() ?? false)
                    {
                        serviceRatesCosmos = new List<ServiceRates>();
                        foreach (var serviceRate in pricingCampaignCommand.ServiceRates)
                        {
                            serviceRatesCosmos.Add(new ServiceRates()
                            {
                                RateGross = serviceRate.RateGross,
                                RateNet = serviceRate.RateNet,
                                ServiceName = serviceRate.ServiceName
                            });
                        }
                    }

                    var price = new Pricing()
                    {
                        PricingId = pricingCampaignCommand.PricingId,
                        DownPayment = pricingCampaignCommand.DownPayment,
                        AnnualMileageUnit = pricingCampaignCommand.AnnualMileageUnit,
                        YearKms = pricingCampaignCommand.YearKms.ToString(),
                        TermInMonths = pricingCampaignCommand.TermInMonths.ToString(),
                        MonthFee = pricingCampaignCommand.MonthFee,
                        MonthFeeExcludingTaxes = pricingCampaignCommand.MonthFeeExcludingTaxes,
                        DebitInterest = pricingCampaignCommand.DebitInterest,
                        EffectiveInterest = pricingCampaignCommand.EffectiveInterest,
                        TotalAmountToBePaid = pricingCampaignCommand.TotalAmountToBePaid,
                        ExcessMileageRate = pricingCampaignCommand.ExcessMileageRate,
                        UnderMileageRate = pricingCampaignCommand.UnderMileageRate,
                        ServiceRates = serviceRatesCosmos

                    };
                    pricings.Add(price);
                };
                campaignCosmos.Pricings.AddRange(pricings);
            }

            //LoanPrices
            if (campaignCreateCommand?.Pricings?.LoanPrices?.Any() ?? false)
            {
                var loanPrices = new List<LoanPrice>();
                campaignCosmos.LoanPrices = new List<LoanPrice>();
                foreach (var loanPricesCommand in campaignCreateCommand.Pricings.LoanPrices)
                {
                    var loanPrice = new LoanPrice()
                    {
                        PricingId = loanPricesCommand.PricingId,
                        DownPayment = loanPricesCommand.DownPayment,
                        TermInMonths = loanPricesCommand.TermInMonths.ToString(),
                        MonthFee = loanPricesCommand.MonthFee,
                        MonthFeeExcludingTaxes = loanPricesCommand.MonthFeeExcludingTaxes,
                        DebitInterest = loanPricesCommand.DebitInterest,
                        EffectiveInterest = loanPricesCommand.EffectiveInterest,
                        TotalAmountToBePaid = loanPricesCommand.TotalAmountToBePaid
                    };

                    loanPrices.Add(loanPrice);
                };
                campaignCosmos.LoanPrices.AddRange(loanPrices);
            }

            //SalePrices
            if (campaignCreateCommand?.Pricings?.SalePrices?.Any() ?? false)
            {
                var salePrices = new List<SalePrice>();
                campaignCosmos.SalePrices = new List<SalePrice>();
                foreach (var salePriceCommand in campaignCreateCommand.Pricings.SalePrices)
                {
                    var salePrice = new SalePrice()
                    {
                        PricingId = salePriceCommand.PricingId,
                        Price = salePriceCommand.Price ?? 0,
                        PriceExcludingTaxes = salePriceCommand.PriceExcludingTaxes,
                        Type = salePriceCommand.Type?.ToString()
                    };
                    salePrices.Add(salePrice);
                };
                campaignCosmos.SalePrices.AddRange(salePrices);
            }

            //Images                                    
            if (campaignCreateCommand.Images?.Images?.Any() ?? false)
            {
                List<Image> imagesCosmos = new List<Image>();
                vehicleCosmos.Images = new List<Image>();

                foreach (var image in campaignCreateCommand.Images.Images)
                {
                    imagesCosmos.Add(new Image()
                    {
                        //Date = "",
                        //CampaignId = "",
                        Description = image.Description,
                        //CampaignIdOmega ="",
                        CountryImageId = image.CountryImageId,
                        //CountrySource = "",
                        //StatusImage = "",
                        Tags = image.Tags,
                        UrlCountry = image.UrlCountry,
                        //UrlStorage = "",
                        View = image.View,
                        //ViewId = ""                       
                    });
                }
                vehicleCosmos.Images.AddRange(imagesCosmos);
            }
            //OtherImages
            if (campaignCreateCommand.Images?.OtherImages?.Any() ?? false)
            {
                List<Image> otherImagesCosmos = new List<Image>();
                vehicleCosmos.OtherImages = new List<Image>();

                foreach (var otherImage in campaignCreateCommand.Images.OtherImages)
                {
                    otherImagesCosmos.Add(new Image()
                    {
                        //Date = "",
                        //CampaignId = "",
                        Description = otherImage.Description,
                        //CampaignIdOmega ="",
                        CountryImageId = otherImage.CountryImageId,
                        //CountrySource = "",
                        //StatusImage = "",
                        Tags = otherImage.Tags,
                        UrlCountry = otherImage.UrlCountry,
                        //UrlStorage = "",
                        View = otherImage.View,
                        //ViewId = ""
                    });
                }
                vehicleCosmos.OtherImages.AddRange(otherImagesCosmos);
            }

            // CustomAttributes
            if (campaignCreateCommand.Metadata?.Vehicle?.CustomAttributes?.Any() ?? false)
            {
                vehicleCosmos.CustomAttributes = new List<CustomAttribute>();
                foreach (var customAttribute in campaignCreateCommand.Metadata?.Vehicle?.CustomAttributes)
                {
                    vehicleCosmos.CustomAttributes.Add(new CustomAttribute() { Key = customAttribute.Key, Value = customAttribute.Value });
                }

                vehicleCosmos.Options = campaignCreateCommand.Metadata?.Vehicle?.Options;
                vehicleCosmos.CylinderCount = campaignCreateCommand.Metadata?.Vehicle?.CylinderCount;
                vehicleCosmos.TorqueValue = campaignCreateCommand.Metadata?.Vehicle?.TorqueValue;
                vehicleCosmos.TorqueUnit = campaignCreateCommand.Metadata?.Vehicle?.TorqueUnit;
                vehicleCosmos.MaxTorqueRpm = campaignCreateCommand.Metadata?.Vehicle?.MaxTorqueRpm;
                vehicleCosmos.GearCount = campaignCreateCommand.Metadata?.Vehicle?.GearCount;
                vehicleCosmos.GrossCombinationMass = campaignCreateCommand.Metadata?.Vehicle?.GrossCombinationMass;
                vehicleCosmos.GrossVehicleMass = campaignCreateCommand.Metadata?.Vehicle?.GrossVehicleMass;
                vehicleCosmos.ServiceHistory = campaignCreateCommand.Metadata?.Vehicle?.ServiceHistory;
            }

            //BatteryInformation
            if (campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation != null)
            {
                var batteryInformation = new BatteryInformation()
                {
                    AreBatteriesIncluded = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.AreBatteriesIncluded ?? false,
                    BatteriesRequired = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.BatteriesRequired ?? false,
                    BatteryCellComposition = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.BatteryCellComposition,
                    BatteryType = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.BatteryType,
                    BatteryWeight = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.BatteryWeight ?? 0,
                    BatteryWeightUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.BatteryWeightUnitOfMeasure,
                    FlashPoint = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.FlashPoint ?? 0,
                    GhsClassificationClass = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.GhsClassificationClass,
                    HazmatUnitedNationsRegulatoryId = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.HazmatUnitedNationsRegulatoryId,
                    LithiumBatteryEnergyContent = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.LithiumBatteryEnergyContent ?? 0,
                    LithiumBatteryEnergyContentunitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.LithiumBatteryEnergyContentunitOfMeasure,
                    LithiumBatteryPackaging = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.LithiumBatteryPackaging,
                    LithiumBatteryWeight = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.LithiumBatteryWeight ?? 0,
                    LithiumBatteryWeightUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.LithiumBatteryWeightUnitOfMeasure,
                    NumberOfBatteries = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.NumberOfBatteries,
                    NumberOfLithiumIonCells = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.NumberOfLithiumIonCells ?? 0,
                    NumberOfLithiumMetalCells = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.NumberOfLithiumMetalCells ?? 0,
                    SafetyDataSheetUrl = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.SafetyDataSheetUrl,
                    SupplierDeclaredDgHzRegulation = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.SupplierDeclaredDgHzRegulation,
                    ItemVolume = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.ItemVolume ?? 0,
                    ItemVolumeUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.BatteryInformation?.ItemVolumeUnitOfMeasure,
                };
                vehicleCosmos.BatteryInformation = batteryInformation;
            }

            //MaintenanceInfo            
            if (campaignCreateCommand.Metadata?.Vehicle?.ConditionMaintenanceInfo?.MaintenanceInfo?.Any() ?? false)
            {
                vehicleCosmos.ConditionMaintenanceInfo = new ConditionMaintenanceInfo()
                {
                    MaintenanceInfo = new List<MaintenanceInfo>()
                };

                List<MaintenanceInfo> maintenanceInfosCosmos = new List<MaintenanceInfo>();
                foreach (var maintenanceInfoCommand in campaignCreateCommand.Metadata?.Vehicle?.ConditionMaintenanceInfo.MaintenanceInfo)
                {
                    MaintenanceInfo maintenanceCosmos = new MaintenanceInfo()
                    {
                        DateIn = maintenanceInfoCommand.DateIn,
                        DateOut = maintenanceInfoCommand.DateOut,
                        Mileage = maintenanceInfoCommand.Mileage ?? maintenanceInfoCommand.Mileage.Value,
                        MileageUnitOfMeasure = maintenanceInfoCommand.MileageUnitOfMeasure,
                        OperationList = maintenanceInfoCommand.OperationList,
                        Supplier = maintenanceInfoCommand.Supplier
                    };
                    maintenanceInfosCosmos.Add(maintenanceCosmos);
                }
                vehicleCosmos.ConditionMaintenanceInfo.MaintenanceInfo = maintenanceInfosCosmos;
            }
            vehicleCosmos.TaxHorsepower = campaignCreateCommand.Metadata?.Vehicle?.TaxHorsepower;
            vehicleCosmos.TaxHorsepowerUnitOfMeasure = campaignCreateCommand.Metadata?.Vehicle?.TaxHorsepowerUnitOfMeasure;

            if (campaignCreateCommand.MarketplaceMetadata.Any())
            {
                foreach (var mkMetadata in campaignCreateCommand.MarketplaceMetadata)
                {
                    var upsertingCampaignMarketplace = new RepositoryCosmosDB.Models.CampaignMarketplace()
                    {
                        MarketplaceId = mkMetadata.MarketplaceId,
                        Metadata = _mapper.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(mkMetadata.MetadataCustomization)
                    };
                    if (campaignCosmos.CampaignMarketplaces == null)
                    {
                        campaignCosmos.CampaignMarketplaces = [upsertingCampaignMarketplace];
                    }
                    else
                    {
                        var campaignMarketplaceToUpdate = campaignCosmos.CampaignMarketplaces?.SingleOrDefault(x => x.MarketplaceId == mkMetadata.MarketplaceId);
                        //Already exist
                        if (campaignMarketplaceToUpdate == null)
                        {
                            campaignCosmos.CampaignMarketplaces.Add(upsertingCampaignMarketplace);
                        }
                        else
                        {
                            campaignMarketplaceToUpdate.Metadata = _mapper.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(mkMetadata.MetadataCustomization);
                        }
                    }
                }
            }

            if (campaignCreateCommand.MkPricingsCommand.Any())
            {
                foreach (var mkPricings in campaignCreateCommand.MkPricingsCommand)
                {
                    var upsertingCampaignMarketplace = new RepositoryCosmosDB.Models.CampaignMarketplace()
                    {
                        MarketplaceId = mkPricings.MarketplaceId,
                        Pricings = _mapper.Map<List<RepositoryCosmosDB.Models.Pricing>>(mkPricings.PricingsModel),
                        SalePrices = _mapper.Map<List<RepositoryCosmosDB.Models.SalePrice>>(mkPricings.SalePriceModel),
                        LoanPrices = _mapper.Map<List<RepositoryCosmosDB.Models.LoanPrice>>(mkPricings.LoanPriceModel),
                        AvailableFinanceModes = mkPricings.AvailableFinanceModes
                    };

                    if (campaignCosmos.CampaignMarketplaces == null)
                    {
                        campaignCosmos.CampaignMarketplaces = [upsertingCampaignMarketplace];
                    }
                    else
                    {
                        var campaignMarketplaceToUpdate = campaignCosmos.CampaignMarketplaces?.SingleOrDefault(x => x.MarketplaceId == mkPricings.MarketplaceId);
                        //Already exist
                        if (campaignMarketplaceToUpdate == null)
                        {
                            campaignCosmos.CampaignMarketplaces.Add(upsertingCampaignMarketplace);
                        }
                        else
                        {
                            campaignMarketplaceToUpdate.MarketplaceId = upsertingCampaignMarketplace.MarketplaceId;
                            campaignMarketplaceToUpdate.Pricings = upsertingCampaignMarketplace.Pricings;
                            campaignMarketplaceToUpdate.SalePrices = upsertingCampaignMarketplace.SalePrices;
                            campaignMarketplaceToUpdate.LoanPrices = upsertingCampaignMarketplace.LoanPrices;
                            campaignMarketplaceToUpdate.AvailableFinanceModes = upsertingCampaignMarketplace.AvailableFinanceModes;
                        }
                    }
                }
            }

            i18NItems[0].Car = vehicleCosmos;

            campaignCosmos.I18NItems = [.. i18NItems];

            return campaignCosmos;
        }

        /// <summary>
        /// Fill pricing in the related group of the campaignData from campaign
        /// </summary>
        /// <param name="campaign"></param>
        /// <param name="campaignData"></param>
        internal protected virtual void FillAllPricingsData(Campaign campaign, CampaignData campaignData)
        {
            if (campaignData?.CampaignGroup is null)
            {
                throw new ArgumentNullException(nameof(campaignData));
            }

            List<CampaignData.PricingGroupData> pricingsGroupData = new List<CampaignData.PricingGroupData>();

            if (campaign.Pricings != null && campaign.Pricings.Any())
            {
                var pricings = campaign.Pricings.Select(x =>
                    new CampaignData.PricingGroupData(x.PricingId,
                    int.TryParse(x.YearKms, out var aux) ? aux : 0,
                    int.TryParse(x.TermInMonths, out var aux2) ? aux2 : 0,
                    x.MonthFee ?? 0,
                    x.AnnualMileageUnit,
                    x.DownPayment ?? 0
                    )
                );
                pricingsGroupData.AddRange(pricings);
            }
            if (campaign.SalePrices != null && campaign.SalePrices.Any())
            {
                var salePrices = campaign.SalePrices.Select(x =>
                    new CampaignData.PricingGroupData(x.PricingId, x.Price, x.Type)
                );
                pricingsGroupData.AddRange(salePrices);
            }
            if (campaign.LoanPrices != null && campaign.LoanPrices.Any())
            {
                var loanPrices = campaign.LoanPrices.Select(x =>
                    new CampaignData.PricingGroupData(x.PricingId,
                    int.TryParse(x.TermInMonths, out var aux2) ? aux2 : 0,
                    x.MonthFee ?? 0,
                    downPayment: x.DownPayment)
                );
                pricingsGroupData.AddRange(loanPrices);
            }
            campaignData.CampaignGroup.PricingGroups = pricingsGroupData;
        }
        /// <summary>
        /// fill stock campaign data
        /// </summary>
        /// <param name="campaignData"></param>
        /// <param name="campaign"></param>
        internal protected virtual void FillAllStockCampaignData(CampaignData campaignData, Campaign campaign)
        {
            campaignData.StockQuantity = campaign.InitialStock.HasValue ? campaign.InitialStock.Value : 0;
            campaignData.LastUpdate = DateTime.Now.ToUniversalTime();
            campaignData.StockCountryQuantity = campaign.InitialStock.HasValue ? campaign.InitialStock.Value : 0;
        }

        /// <summary>
        /// Validate campaign create commands
        /// Validate PlateNumberValidation
        /// Valid values validation 
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <returns></returns>
        public async Task<ValidationResultObject> ValidateCampaign(CampaignCreateCommand campaignCreateCommand)
        {
            var campaignIdLog = campaignCreateCommand.CountrySource + " " + campaignCreateCommand.CampaignId;
            var receivedJson = JsonConvert.SerializeObject(campaignCreateCommand);

            //1. Validate the required and format of the data

            // Validate campaign create commands
            var validationResult = ValidateCampaignCommands(campaignCreateCommand);
            if (!validationResult.Result) return validationResult;

            //2. Validate if the platenumber exists
            ValidatePlateNumber(campaignCreateCommand);

            //3. Validate against the valid values
            await _campaignValidationService.ValidateValidValues(campaignCreateCommand, campaignCreateCommand.Owner, (string)campaignIdLog, receivedJson, validationResult.ErrorDescription);

            if (validationResult.ErrorDescription?.Any() ?? false)
            {
                validationResult.Result = false;
            }

            return validationResult;
        }

        /// <summary>
        /// Check if plate number already exists
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <exception cref="PlateNumberConflictException">if plate number exists</exception>
        internal virtual void ValidatePlateNumber(CampaignCreateCommand campaignCreateCommand)
        {
            //return validationResult;
            var plateNumber = campaignCreateCommand?.Metadata.Vehicle.VehicleSKU.PlateNumber;
            var marketplaces = new List<string>
            {
                campaignCreateCommand.MarketplaceId
            };
            if (campaignCreateCommand.SecondaryMarketplaces?.Any() ?? false)
            {
                marketplaces = marketplaces.Union(campaignCreateCommand.SecondaryMarketplaces).ToList();
            }
            var existingOmegaId = CheckPlateNumber(marketplaces, plateNumber, campaignCreateCommand.Owner, campaignCreateCommand.CountrySource, campaignCreateCommand?.CurrentCampaignData?.CurrentOmegaId);
            if (!string.IsNullOrWhiteSpace(existingOmegaId))
            {
                throw (new PlateNumberConflictException($"PlateNumber already exists in the campaign with OmegaId: {existingOmegaId}", plateNumber, JsonConvert.SerializeObject(campaignCreateCommand.CampaignModel), campaignCreateCommand.CampaignModel?.CampaignId, Infraestructure.Enums.OperationType.SubmitCampaign));
            }

        }

        /// <summary>        
        /// Campaign custom fluent validations
        /// </summary>
        /// <param name="campaignCreateCommand"></param>                                       
        /// <returns></returns>
        public virtual ValidationResultObject ValidateCampaignCommands(CampaignCreateCommand campaignCreateCommand)
        {
            ValidationResultObject validationResult = new ValidationResultObject()
            {
                Result = true,
                ErrorDescription = new Dictionary<string, List<string>>()
            };

            var result = _campaignValidator.Validate(campaignCreateCommand);
            return ValidationResult(validationResult, result);
        }

        private static ValidationResultObject ValidationResult(ValidationResultObject validationResult, FluentValidation.Results.ValidationResult result)
        {
            if (!result.IsValid)
            {
                validationResult.Result = false;

                foreach (var error in result.Errors)
                {
                    validationResult.ErrorDescription.AddItem(error.ErrorCode, error.ErrorMessage);
                }
            }
            return validationResult;
        }

        /// <summary>        
        /// Metadata command  fluent validations
        /// </summary>
        /// <param name="metadataCommand"></param>                                       
        /// <returns></returns>
        public virtual ValidationResultObject ValidateMetadataCommand(MetadataCommand metadataCommand)
        {
            ValidationResultObject validationResult = new ValidationResultObject()
            {
                Result = true,
                ErrorDescription = new Dictionary<string, List<string>>()
            };

            var result = _campaignMetadataValidator.Validate(metadataCommand);
            if (!result?.IsValid ?? false)
            {
                validationResult.Result = false;

                foreach (var error in result.Errors)
                {
                    validationResult.ErrorDescription.AddItem(error.ErrorCode, error.ErrorMessage);
                }
            }
            return validationResult;
        }

        /// <summary>
        /// Validates the campaign metadata   
        /// </summary>        
        /// <param name="command"></param>
        /// <returns></returns>                
        public async Task<bool> ValidateCampaignMetadata(ValidateCampaignMetadataCommand command)
        {
            bool result = true;
            if (!(command.CampaignModel?.I18NItems?.Any() ?? false))
            {
                throw new ArgumentNullException(nameof(command.CampaignModel));
            }

            if (command.CampaignCosmos is null)
            {
                throw new ArgumentNullException(nameof(command.CampaignCosmos));
            }

            if (command.Errors == null)
            {
                command.Errors = new ValidationResultObject()
                {
                    ErrorDescription = new Dictionary<string, List<string>>()
                };
            }

            CountryDelegationSQL countryDelegation;
            var campaignIdLog = command.CountrySource + " " + command.CampaignId;
            var receivedJson = JsonConvert.SerializeObject(command.CampaignModel);

            //PlateNumberValidation
            var plateNumber = command.CampaignModel?.I18NItems[0]?.Car?.VehicleSKU?.PlateNumber;
            var marketplaces = new List<string>
            {
                command.CampaignCosmos.MarketplaceId
            };
            if (command.CampaignCosmos.SecondaryMarketplaces?.Any() ?? false)
            {
                marketplaces = marketplaces.Union(command.CampaignCosmos.SecondaryMarketplaces).ToList();
            }
            var existingOmegaId = CheckPlateNumber(marketplaces, plateNumber, command.Owner, command.CampaignCosmos.CountrySource, command.CampaignCosmos.Id);
            if (!string.IsNullOrWhiteSpace(existingOmegaId))
            {
                throw (new PlateNumberConflictException($"PlateNumber already exists in the campaign with OmegaId: {existingOmegaId}", plateNumber, JsonConvert.SerializeObject(command.CampaignModel), command.CampaignCosmos?.Id, OperationType.ModifyCampaign));
            }

            try
            {
                countryDelegation = _countryDelegationRepository.GetByIdWithCountry(command.CountryDelegationId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: $"Error getting countryDelegaton to validate metadata: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            //Validate locale
            foreach (var i18nItemsModel in command.CampaignModel.I18NItems)
            {
                var i18nItems = command.CampaignCosmos?.I18NItems?.FirstOrDefault(x => x.Locale == i18nItemsModel.Locale);
                if (i18nItems == null)
                {
                    result = false;
                    command.Errors.ErrorDescription.AddItem("locale", $"The locale {i18nItemsModel.Locale} doesn't exist in the campaign.");

                }
            }
            // Create Metadata command to validate
            MetadataCommand metadataCommand = CreateMetadataCommand(command.CampaignModel, command.CampaignCosmos, command.Owner);

            // Metadata fluent validation
            var validationResult = ValidateMetadataCommand(metadataCommand);
            //If the metadata is wrong, don't continue
            if (!validationResult.Result)
            {
                result = false;
                command.Errors.ErrorDescription.AddRange(validationResult.ErrorDescription);
                return result;
            }
            // Validate metadata valid values    
            await _campaignValidationService.ValidateMetadataValidValues(metadataCommand, command.Owner, marketplaces, campaignIdLog, receivedJson, command.Errors.ErrorDescription);
            return (!command.Errors.ErrorDescription.Any()) && result;
        }

        /// <summary>
        /// Look for the 'countrydelegation' with the given marketplaceId and countrySource
        /// </summary>
        /// <param name="marketplaceId"></param>
        /// <param name="countrySource"></param>
        /// <param name="owner"></param>
        /// <param name="secondaryMarketplaces"></param>
        /// <param name="secondaryErrors"></param>
        /// <param name="primaryError"></param>
        /// <returns></returns>
        public async Task<(List<CountryDelegationSecurityData>, CampaignMarketplaceValidationErrors)> ValidateMarketplaceIdsAsync(string marketplaceId, string countrySource, string owner, List<string> secondaryMarketplaces, List<string> secondaryErrors, List<string> primaryError)
        {
            if (string.IsNullOrEmpty(marketplaceId))
            {
                throw new ArgumentException($"'{nameof(marketplaceId)}' cannot be null or empty", nameof(marketplaceId));
            }

            try
            {
                var (countryDelegations, errors) = await _campaignValidationService.ValidateMarketplaceIdsAsync(marketplaceId, countrySource, owner, secondaryMarketplaces, null, null);
                //primaryError = primaryErrorAux;
                //secondaryErrors = secondaryErrorsAux;

                return (countryDelegations, errors);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error validating MarketplaceIds.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        /// <summary>
        /// Convert list to string
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        public static string ConvertListToString(Dictionary<string, List<string>> data)
        {
            string result = string.Empty;
            if (data?.Count > 0)
            {
                foreach (var d in data)
                {
                    d.Value.ForEach(p => result += p + ";");
                }
            }
            return result;
        }

        /// <summary>
        /// Read all campaigns with launch or duedate today
        /// </summary>
        /// <returns></returns>
        public (bool, Dictionary<string, List<int>>) ProcessLaunchDueDate()
        {
            Dictionary<string, List<int>> operationIds = null;
            List<CampaignSQL> newCampaigns = null;
            List<CampaignSQL> expiredCampaigns = null;

            try
            {
                if (!_campaignRepository.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns))
                {
                    return (true, operationIds);
                }
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error getting campaigns by due and launch date.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            if (newCampaigns?.Any() ?? false)
            {
                try
                {
                    var campaignGroupIds = newCampaigns.Select(s => s.CampaignGroup.Id).ToList();
                    _campaignGroupCountryDelegationRepository.UpdateStatusByLaunchDate(campaignGroupIds);
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog("", LogCodes.Error, "", "ProcessLaunchDueDate: Error updating status of the campaignGroupCountryDelegations: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    throw;
                }
            }

            if (expiredCampaigns?.Any() ?? false)
            {

                foreach (var c in expiredCampaigns)
                {
                    CancelCampaignResult result = null;
                    try
                    {
                        var countryDelegationId = (c.CampaignGroup?.CampaignGroupCountryDelegation?.FirstOrDefault()?.CountryDelegation.Id) ?? 0;
                        (result, operationIds) = CancelCampaign(new CancelCampaignCommand(c.OmegaId.ToString(), reason: CancelCampaignReason.DueDate, force: false)).GetAwaiter().GetResult();
                    }
                    catch (ActiveOrdersException ex)
                    {
                        _plasmaLogger.WriteLog("", LogCodes.Warning, "", $"The campaign {c.OmegaId} has active orders" + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                        continue;
                    }
                    catch (Exception ex)
                    {
                        _plasmaLogger.WriteLog("", LogCodes.Error, "", "Error adding expired campaigns to campaignsToRequest: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                        throw;
                    }
                    switch (result.CancelCampaignResultEnum)
                    {
                        case CancelCampaignResultEnum.Ok:
                            _plasmaLogger.WriteLog(c.Id.ToString(), LogCodes.CampaignCancellation, "", $"The campaign {c.Id} was cancelled when the duedate was reached");
                            break;
                        case CancelCampaignResultEnum.Error:
                            _plasmaLogger.WriteLog(c.Id.ToString(), LogCodes.Error, "", $"The campaign {c.Id} could't be cancelled when the duedate was reached");
                            break;
                        case CancelCampaignResultEnum.NotFound:
                            _plasmaLogger.WriteLog(c.Id.ToString(), LogCodes.Error, "", $"The campaign {c.Id} could't be cancelled it was not found");
                            break;
                        case CancelCampaignResultEnum.AlreadyRequested:
                        case CancelCampaignResultEnum.WrongStatus:
                        default:
                            _plasmaLogger.WriteLog(c.Id.ToString(), LogCodes.Warning, "", $"The campaign {c.Id} could't be cancelled due to {result.CancelCampaignResultEnum} - Status: {c.ValidationStatus} - OmegaId: {c.OmegaId} - Details : {result.Details}");
                            break;
                    }

                }
            }
            return (true, operationIds);
        }

        /// <summary>
        /// GetByIdWithStock
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public virtual IEnumerable<CampaignSQL> GetByIdWithStock(List<string> data)
        {
            try
            {
                return _campaignRepository.GetByIdWithStock(data);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error GetByIdWithStock. Error: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        /// <summary>
        /// Generate a new CampaignCloseOperation reqest to be sent to the marketplace
        /// </summary>
        /// <param name="campaignSQL"></param>
        /// <param name="force"></param>
        /// <returns></returns>
        public async Task<(Dictionary<string, List<int>>, bool)> CampaignCloseOperation(SimplyCampaignSQL campaignSQL, bool force = false)
        {
            string warning;
            Dictionary<string, List<int>> operationIds;
            bool closeOperationReturned;
            try
            {
                (warning, operationIds, closeOperationReturned) = await _campaignRepository.CloseOperationWithEvolution(campaignSQL, force: force);
                if (!string.IsNullOrWhiteSpace(warning))
                {
                    _plasmaLogger.WriteLog(campaignSQL.OmegaId, LogCodes.SubmitCampaignCloseOperationFeeds, errorDescription: $"There is the following warning {warning}");
                }
            }
            catch (ActiveOrdersException)
            {
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignSQL.OmegaId, LogCodes.Error, errorDescription: $"Error creating request of type CampaignCloseOperation: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return (operationIds, closeOperationReturned);
        }

        /// <summary>
        /// Allow duplicate cars with the same information
        /// </summary>
        /// <param name="countryDelegation"></param>
        /// <returns></returns>
        internal protected virtual bool AllowDuplicatedGroups(CountryDelegationSecurityData countryDelegation)
        {
            var marketplace = countryDelegation?.MarketplaceType;
            if (marketplace == null)
                throw new ArgumentException(nameof(countryDelegation));
            // 5. Create campaign
            return !(marketplace == MarketplaceTypeEnum.Amz.ToString());
        }
        /// <summary>
        /// Get campaigns list by country status and sold tag
        /// </summary>
        /// <param name="owner"></param>
        /// <param name="countrySource"></param>
        /// <param name="draft"></param>
        /// <param name="limit"></param>
        /// <param name="offset"></param>
        /// <param name="search"></param>
        /// <param name="sort"></param>
        /// <param name="sortType"></param>
        /// <param name="status"></param>
        /// <param name="sold"></param>
        /// <param name="withStock">Campaigns with no stock</param>
        /// <param name="plateNumber"></param>
        /// <param name="modificationDateFrom"></param>
        /// <param name="modificationDateTo"></param>
        /// <param name="campaignId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<PagedResult<CampaignModelDetailSQL>> GetCampaignsByCountryStatus(string owner, string countrySource, bool draft, int limit = 10, int offset = 0, string search = "", string sort = "", Direction sortType = Direction.ASC, string status = null, bool? sold = null, bool? withStock = null, string plateNumber = null, string modificationDateFrom = null, string modificationDateTo = null, string campaignId = null, bool? soldWithErrors = null)
        {
            PagedResult<CampaignModelDetailSQL> campaigns;
            try
            {
                campaigns = await _campaignRepository.GetCampaignsByCountryStatus(search: search, sort: sort, sortType: sortType, owner: owner, countrySource: countrySource, status: status, sold: sold, draft: draft, withStock, limit: limit, offset: offset, plateNumber: plateNumber, modificationDateFrom: modificationDateFrom, modificationDateTo: modificationDateTo, campaignId: campaignId, soldWithErrors: soldWithErrors);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error in GetCampaignsByCountryStatus.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return campaigns;
        }

        /// <summary>
        /// Get campaign launch date
        /// </summary>
        /// <param name="campaignId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public DateTime? GetLaunchDate(string campaignId)
        {
            try
            {
                return _campaignRepository.GetLaunchDate(campaignId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error in GetLaunchDate.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }
        /// <summary>
        /// Set campaign launch date and due date.
        /// </summary>
        /// <param name="command"></param>
        /// <returns>true if campaign is modificated</returns>
        public (bool, Dictionary<string, List<int>>) SetDates(DatesModificationCommand command)
        {
            try
            {
                var setDatesResult = _campaignRepository.SetDates(command.OmegaId, command.DueDate, command.LaunchDate);
                if (setDatesResult.Item1)
                {
                    _campaignCosmoServices.SetDates(command.OmegaId, command.LaunchDate, command.DueDate);
                }
                return setDatesResult;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error in SetDates.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }
    }
}


Y necesito:
- Saber si se puede sacar a otra función el "if (campaignCreateCommand.MkPricingsCommand.Any())" y su lógica
- testear hacer un test de dicha función 
- Si no es posible, sería hacer un test de MapCommandToCosmos donde se testee esa parte

Esta es la clase de tests que hay:

using Ald.MasterDataServices;
using Ald.Omega.Dispatcher.Application.CampaignImages;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.CampaignService;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Helpers;
using Ald.Omega.PlasmaLogger.Interfaces;
using ALD.RepositoryBaseCosmosDB.Settings;
using AutoFixture;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using ImageProcessor.Models;
using Infrastructure;
using Infrastructure.Exceptions;
using MarketplaceCommunicator;
using MarketplaceCommunicator.Helpers;
using MediatR;
using Microsoft.Extensions.Localization;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Base;
using Omega.Business.Models.Campaign;
using Omega.Business.Models.Campaign.Creation;
using Omega.Business.Models.Campaign.Modification;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using ServicesSQLServer.CampaignUnitOfWork;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignServiceTest_L0
    {
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IOwnerRepository> _ownerRepository;
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
        private Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<IMapper> _mapper;
        private readonly Mock<ICampaignGroupRepository> _campaignGroupRepository;
        private readonly Mock<ICountryRepository> _countryRepository;
        private readonly Mock<IHttpClientFactory> _httpClientFactory;
        private readonly IOptions<Infrastructure.ServiceSettings> _serviceSettings;
        private readonly Mock<ICampaignUnitOfWork> _campaignUnitOfWork;
        private readonly Mock<ICampaignGroupCountryDelegationRepository> _campaignGroupCountryDelegationRepository;
        private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Mock<IImageHelper> _imageHelper;
        private readonly Mock<IOptions<AzureStorageConfig>> _azureStorageConfig;
        private readonly Mock<IOptionsSnapshot<CosmosConnectionSettings>> _settings;
        private readonly IStringLocalizerFactory _localizerFactory;
        private readonly Mock<ICampaignValidationService> _campaignValidationService;
        private readonly Mock<ICampaignImagesService> _campaignImagesService;
        private readonly Mock<IMasterDataService> _masterDataService;
		private readonly Fixture _fixture;
		private CampaignCreateCommand _defaultCampaignCreateCommand = null;

        public CampaignServiceTest_L0()
        {
            _fixture = new Fixture();
			_defaultCampaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign("1", "ES", "LDA");
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _ownerRepository = new Mock<IOwnerRepository>();
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            _campaignValidationService = new Mock<ICampaignValidationService>();
            _mapper = new Mock<IMapper>();
            _masterDataService = new Mock<IMasterDataService>();
            _countryDelegationRepository.Setup(p => p.GetMarketplaceTypeByMarketplaceId("A1RKKUPIHCS9HS", "ES")).Returns(MarketplaceTypeEnum.Amz);
            _countryDelegationRepository.Setup(p => p.GetMarketplaceTypeByMarketplaceId("CMS", "ES")).Returns(MarketplaceTypeEnum.Partner);
            _countryDelegationRepository.Setup(p => p.GetMarketplaceTypeByMarketplaceId("LDA", "ES")).Returns(MarketplaceTypeEnum.Partner);

            _countryDelegationRepository.Setup(p => p.GetByIdWithCountry(It.IsAny<int>())).Returns(new CountryDelegationSQL(new OwnerSQL(), MarketplaceDelegationFactory.NewCMSPartnerMarketplaceDelegation()));
            _campaignValidationService.Setup(p => p.ValidateMetadataValidValues(It.IsAny<MetadataCommand>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>())).Returns(Task.FromResult(true));

            _mapper.Setup(x => x.Map<Campaign, CampaignModel>(It.IsAny<Campaign>())).Returns(new CampaignModel());

            _mapper.Setup(x => x.Map<CampaignModelCreationDTO, Campaign>(It.IsAny<CampaignModelCreationDTO>())).Returns(FillCampaign());

            _mapper.Setup(x => x.Map<CampaignModelCreationDTO>(It.IsAny<CampaignModelModificationDTO>())).Returns(new CampaignModelCreationDTO());


            _mapper.Setup(x => x.Map<PricingGroupSQL>(It.IsAny<Pricing>())).Returns(new PricingGroupSQL("100", 15000, 24, 200, 0, FinanceModes.leasing, InfrastructureConstants.kms));
            _mapper.Setup(x => x.Map<PricingGroupSQL>(It.IsAny<SalePrice>())).Returns(new PricingGroupSQL("100", 15000, 24, 200, 0, FinanceModes.leasing, InfrastructureConstants.kms));
            _mapper.Setup(x => x.Map<PricingGroupSQL>(It.IsAny<LoanPrice>())).Returns(new PricingGroupSQL("100", 15000, 24, 200, 0, FinanceModes.leasing, InfrastructureConstants.kms));


            _campaignGroupRepository = new Mock<ICampaignGroupRepository>();
            _countryRepository = new Mock<ICountryRepository>();
            _httpClientFactory = new Mock<IHttpClientFactory>();
            _campaignUnitOfWork = new Mock<ICampaignUnitOfWork>();
            _campaignGroupCountryDelegationRepository = new Mock<ICampaignGroupCountryDelegationRepository>();
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>();
            _imageHelper = new Mock<IImageHelper>();
            _azureStorageConfig = new Mock<IOptions<AzureStorageConfig>>();

            _localizerFactory = null;
            _settings = new Mock<IOptionsSnapshot<CosmosConnectionSettings>>();
            _settings.Setup(p => p.Get(It.IsAny<string>())).Returns(new CosmosConnectionSettings()
            {
                CosmosUri = "https://localhost:8081",
                AuthKey = "C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==",
                CosmosDatabaseName = "omega-test"
            });
            _serviceSettings = Options.Create(new Infrastructure.ServiceSettings() { });
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _campaignRepository.Setup(p => p.CheckExistingPlateNumber(It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(string.Empty);
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));

            _campaignImagesService = new Mock<ICampaignImagesService>();
        }

        [Fact]
        public void GetCampaignById_WithDataInRepository_ShouldReturnData()
        {
            //Arrange
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignReposAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignReposAux.Setup(p => p.GetByIds(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(CampaignTestFactory.FillCampaignSQL());
            var service = CreateDefaultServiceBase(campaignReposAux);
            //Act
            var result = service.Object.GetCampaignById("", "", "", false, IdType.InternalId);
            //Assert
            result.Should().NotBeNull();

            //Arrange
            campaignReposAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignReposAux.Setup(p => p.GetByIds(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Throws<Exception>();
            service = CreateDefaultServiceBase(campaignReposAux);
            //Act
            result = service.Object.GetCampaignById("", "", "", false, IdType.InternalId);
            //Assert
            result.Should().BeNull();
        }
        [Fact]
        public void GetCountryCampaign_WithDataInRepository_ShouldReturnData()
        {
            //Arrange
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignReposAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignReposAux.Setup(p => p.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(CampaignTestFactory.FillCampaignSQL());
            var service = CreateDefaultServiceBase(campaignReposAux);
            //Act
            var result = service.Object.GetCountryCampaign("1", "ES");
            //Assert
            result.Should().NotBeNull("Should be ok");

            //Arrange
            campaignReposAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignReposAux.Setup(p => p.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Throws<Exception>();
            service = CreateDefaultServiceBase(campaignReposAux);
            //Act
            result = service.Object.GetCountryCampaign("1", "ES");
            //Assert
            result.Should().BeNull("Get by OmegaId error");

            //Arrange
            Mock<IOwnerRepository> ownerRepositoryAux = new Mock<IOwnerRepository>();
            ownerRepositoryAux.Setup(p => p.GetOwnerByCountryCode(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>())).Throws<Exception>();
            service = CreateDefaultServiceBase(ownerRepoParam: ownerRepositoryAux);
            //Act
            result = service.Object.GetCountryCampaign("1", "ES");
            //Assert
            result.Should().BeNull("Get owner by country code error");

            //Arrange - With international el ownerRepository is not called
            ownerRepositoryAux = new Mock<IOwnerRepository>();
            ownerRepositoryAux.Setup(p => p.GetOwnerByCountryCode(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>())).ReturnsAsync(new OwnerSQL());
            service = CreateDefaultServiceBase(ownerRepoParam: ownerRepositoryAux);
            //Act
            result = service.Object.GetCountryCampaign("1", "IN");
            //Assert
            ownerRepositoryAux.Verify(p => p.GetOwnerByCountryCode(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>()), Times.Never);
            result.Should().NotBeNull("International ok");


            //Arrange - No Id
            service = CreateDefaultServiceBase(ownerRepoParam: ownerRepositoryAux);
            //Act
            Action act = () => service.Object.GetCountryCampaign("", "IN");
            //Assert
            act.Should().Throw<ArgumentException>("No country code");


			//Arrange - no country code
			service = CreateDefaultServiceBase(ownerRepoParam: ownerRepositoryAux);
			//Act
			var result2 = service.Object.GetCountryCampaign("1", "");
			//Assert
			result2.Should().BeNull();
		}

        [Fact]
        public void FillReturnCampaign_WithNoParameters_ShouldReturnArgumentException()
        {
            //Arrange

            var service = CreateDefaultServiceBase(mockFillReturnCampaign: false);
            //Act
            Action act = () => service.Object.FillReturnCampaign(null, CampaignTestFactory.FillCampaignSQL(), FillCampaign());
            //Assert            
            act.Should().Throw<ArgumentNullException>("No CampaignModelCreationDTO");


            //Act
            act = () => service.Object.FillReturnCampaign(_defaultCampaignCreateCommand, null, FillCampaign());
            //Assert            
            act.Should().Throw<ArgumentNullException>("No campaign sql");


            //Act
            act = () => service.Object.FillReturnCampaign(_defaultCampaignCreateCommand, CampaignTestFactory.FillCampaignSQL(),
               null);
            //Assert            
            act.Should().Throw<ArgumentNullException>();

            //arrange mapper error
            _mapper.Setup(x => x.Map<Campaign, CampaignModel>(It.IsAny<Campaign>())).Throws<AutoMapperMappingException>();
			//Act
			act = () => service.Object.FillReturnCampaign(_defaultCampaignCreateCommand, CampaignTestFactory.FillCampaignSQL(),
			   FillCampaign());
			//Assert            
			act.Should().Throw<AutoMapperMappingException>();


			//arrange mapper error
			_mapper.Setup(x => x.Map<Campaign, CampaignModel>(It.IsAny<Campaign>())).Throws<Exception>();
			//Act
			act = () => service.Object.FillReturnCampaign(_defaultCampaignCreateCommand, CampaignTestFactory.FillCampaignSQL(),
			   FillCampaign());
			//Assert            
			act.Should().Throw<Exception>();
		}
        [Fact]
        public void FillReturnCampaign_WithCampaigns_ShouldReturnData()
        {
            //Arrange
            int countryDelegationId = 5;
            var countryDelegations = FillCountryDelegations();
            var service = CreateDefaultServiceBase(mockFillReturnCampaign: false);
            var campaignSQL = CampaignTestFactory.FillCampaignSQL(countryDelegationId);

            //Act
            var result = service.Object.FillReturnCampaign(_defaultCampaignCreateCommand, campaignSQL, FillCampaign());
            //Assert            
            result.Should().NotBeNull();
            result.CampaignGroupId.Should().Be(campaignSQL.CampaignGroup.Id.ToString());
            result.CampaignParentId.Should().Be(campaignSQL.CampaignGroup?.Car?.CampaignParent?.SKU);
            result.CampaignStatus.Should().Be(campaignSQL.ValidationStatus);
        }
        [Fact]
        public void FillReturnCampaign_WithCampaignCreateCommandNull_ShouldReturnArgumentNullException()
        {
            //Arrange
            int countryDelegationCampaign = 5;
            var service = CreateDefaultServiceBase(mockFillReturnCampaign: false);
            //Act
            Action act = () => service.Object.FillReturnCampaign(null, CampaignTestFactory.FillCampaignSQL(countryDelegationCampaign), FillCampaign());
            //Assert            
            act.Should().Throw<ArgumentNullException>();
        }
        [Fact]
        public void CreateCampaignSQL_WithBadParameters_ShouldReturnArgumentException()
        {
            //Arrange
            var countryDelegations = FillCountryDelegations();
            var service = CreateDefaultServiceBase(mockCreateCampaignSQL: false);
            //Act
            Action act = () => service.Object.CreateCampaignSQL(null, countryDelegations, _defaultCampaignCreateCommand, true, null);
            //Assert            
            act.Should().Throw<ArgumentException>();

            //Act
            act = () => service.Object.CreateCampaignSQL(CampaignTestFactory.FillCampaignData(), countryDelegations, null, true, null);
            //Assert            
            act.Should().Throw<ArgumentException>();

			//arrange
			var campaign = CampaignTestFactory.FillCampaignData();
			var campaignGroupExist = CampaignTestFactory.FillCampaignGroupExists();
			campaignGroupExist.CampaignsActive = true;
			Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepoAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepoAux.Setup(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>())).Throws<Exception>();
			service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepoAux, mockCreateCampaignSQL: false);
			//Act
			act = () => service.Object.CreateCampaignSQL(campaign, countryDelegations, _defaultCampaignCreateCommand, allowDuplicatedGroups:false, null);
			act.Should().Throw<CampaignGroupValidationException>("Not allowed duplicated groups and a campaign created");
		}
        [Fact]
        public void CreateCampaignSQL_WithSomeCampaignNotCancelled_ShouldReturnCampaignGroupValidationException()
        {
            //Arrange
            bool allowDuplicatedGroups = false;
            var countryDelegations = FillCountryDelegations();
            var campaign = CampaignTestFactory.FillCampaignData();
            var campaignGroupExist = CampaignTestFactory.FillCampaignGroupExists();
            campaignGroupExist.CampaignsActive = true;


            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepoAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepoAux.Setup(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>())).Returns(campaignGroupExist);
            campaignRepoAux.Setup(p => p.AddWithEvolution(It.IsAny<CampaignData>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<int?>())).Returns((CampaignTestFactory.FillCampaignSQL(), new Dictionary<string, List<int>>()));

            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepoAux, mockCreateCampaignSQL: false);
            //Act
            Action act = () => service.Object.CreateCampaignSQL(campaign, countryDelegations, _defaultCampaignCreateCommand, allowDuplicatedGroups, null);
            //Assert            
            act.Should().Throw<CampaignGroupValidationException>("Not allowed duplicated groups and a campaign created");
            campaignRepoAux.Verify(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>()), Times.Once);


            //Arrange
            allowDuplicatedGroups = false;
            campaignGroupExist = CampaignTestFactory.FillCampaignGroupExists();
            campaignGroupExist.CampaignsActive = false;

            campaignRepoAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepoAux.Setup(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>())).Returns(campaignGroupExist);
            campaignRepoAux.Setup(p => p.AddWithEvolution(It.IsAny<CampaignData>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<int?>())).Returns((CampaignTestFactory.FillCampaignSQL(), new Dictionary<string, List<int>>()));

            service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepoAux, mockCreateCampaignSQL: false);
            //Act
            var result = service.Object.CreateCampaignSQL(campaign, countryDelegations, _defaultCampaignCreateCommand, allowDuplicatedGroups, null);
            //Assert            
            campaignRepoAux.Verify(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>()), Times.Once);
            result.Item1.Should().BeOfType(typeof(CampaignSQL), "Not allowed duplicated groups but all campaigns cancelled");


            //Arrange
            allowDuplicatedGroups = true;
            campaignRepoAux = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepoAux.Setup(p => p.AddWithEvolution(It.IsAny<CampaignData>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<int?>())).Returns((CampaignTestFactory.FillCampaignSQL(), new Dictionary<string, List<int>>()));

            service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepoAux, mockCreateCampaignSQL: false);
            //Act
            result = service.Object.CreateCampaignSQL(campaign, countryDelegations, _defaultCampaignCreateCommand, allowDuplicatedGroups, null);
            //Assert            
            campaignRepoAux.Verify(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>()), Times.Never);
            result.Item1.Should().BeOfType(typeof(CampaignSQL), "Allowed duplicated groups");
        }

        [Fact]
        public async Task CreateCampaignCosmos_WithServiceOk_ShouldReturnCampaignFromService()
        {
            //Arrange
            var campaign = CampaignTestFactory.FillCampaignSQL();
            var campaignGroup = CampaignTestFactory.FillCampaignGroupSQL();
            campaignGroup.Campaigns.FirstOrDefault().SetValidationStatus(CampaignStatus.Created.Description);
            var campaignCosmos = FillCampaign();


            var service = CreateDefaultServiceBase(mockCreateCampaignCosmos: false);
            //Act
            var result = await service.Object.CreateCampaignCosmosAsync(_defaultCampaignCreateCommand, campaign, FillCampaign());
            //Assert            
            result.Should().BeEquivalentTo(campaignCosmos);


            //Arrange
            Mock<ICampaignCosmosDBServices> campaignCosmosServiceAux = new Mock<ICampaignCosmosDBServices>();
            campaignCosmosServiceAux.Setup(p => p.CreateCampaignIfNotExistAsync(It.IsAny<Campaign>(), It.IsAny<string>())).Throws<Exception>();

            service = CreateDefaultServiceBase(campaignCosmosServiceParam: campaignCosmosServiceAux, mockCreateCampaignCosmos: false);
            //Act
            Func<Task> act = async () => await service.Object.CreateCampaignCosmosAsync(_defaultCampaignCreateCommand, campaign, FillCampaign());
            //Assert            
            await act.Should().ThrowAsync<Exception>("Exception in the service");
            campaignCosmosServiceAux.Verify(p => p.CreateCampaignIfNotExistAsync(It.IsAny<Campaign>(), It.IsAny<string>()), Times.Once);


            //Arrange
            campaignCosmosServiceAux = new Mock<ICampaignCosmosDBServices>();
            campaignCosmosServiceAux.Setup(p => p.CreateCampaignIfNotExistAsync(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync((Campaign)null);

            service = CreateDefaultServiceBase(campaignCosmosServiceParam: campaignCosmosServiceAux, mockCreateCampaignCosmos: false);
            //Act
            act = async () => await service.Object.CreateCampaignCosmosAsync(_defaultCampaignCreateCommand, campaign, FillCampaign());
            //Assert            
            await act.Should().ThrowAsync<Exception>("No campaign was created");
            campaignCosmosServiceAux.Verify(p => p.CreateCampaignIfNotExistAsync(It.IsAny<Campaign>(), It.IsAny<string>()), Times.Once);
        }


        [Fact]
        public void FillCampaignData_WithCorrectData_ShouldWorks()
        {
            //Arrange
            string omegaId = "1";
            var countryDelegations = FillCountryDelegations();
            var campaignCosmos = FillCampaign();

            var service = CreateDefaultServiceBase(mockFillCampaignData: false);
            //Act
            var result = service.Object.FillCampaignData(_defaultCampaignCreateCommand, campaignCosmos, countryDelegations, "ES", omegaId);
            //Assert   
            result.Should().NotBeNull();
            result.StockQuantity.Should().Be(campaignCosmos.InitialStock.HasValue ? campaignCosmos.InitialStock.Value : 0);
            result.StockCountryQuantity.Should().Be(campaignCosmos.InitialStock.HasValue ? campaignCosmos.InitialStock.Value : 0);
            result.OmegaId.Should().Be(omegaId);


            //arrange campaignImagesService -> Exception
            _campaignImagesService.Setup(p => p.FillAllImagesData(It.IsAny<Campaign>(), It.IsAny<CampaignData>())).Throws<Exception>();
			//act
			Action act = () => service.Object.FillCampaignData(_defaultCampaignCreateCommand, campaignCosmos, countryDelegations, "ES", omegaId);
            //assert
            act.Should().Throw<Exception>();
		}

        [Fact]
        public void FillCosmosCampaign_WithCorrectData_ShouldReturnCosmosCampaign()
        {
            //Arrange
            int countryDelegationId = 5;
            var service = CreateDefaultServiceBase(mockFillCosmosCampaign: false);

            //Act
            var result = service.Object.FillCosmosCampaign(_defaultCampaignCreateCommand, countryDelegationId);
            //Assert            
            result.Should().NotBeNull();
            var campaign = FillCampaign();
            campaign.CountryDelegationId = countryDelegationId.ToString();
            result.Should().BeOfType(typeof(Campaign));


			//arrange campaignImagesService -> Exception
			service = CreateDefaultServiceBase(mockFillCosmosCampaign: false);
			_campaignCosmosDBServices.Setup(p => p.AddCreateDataForAllImagesFromCampaign(It.IsAny<Campaign>())).Throws<Exception>();
			//act
			Action act = () => service.Object.FillCosmosCampaign(_defaultCampaignCreateCommand, countryDelegationId);
			//assert
			act.Should().Throw<Exception>();

			//arrange
			service = CreateDefaultServiceBase(mockFillCosmosCampaign: false);
			service.Setup(p => p.MapCommandToCosmos(It.IsAny<CampaignCreateCommand>())).Throws<AutoMapperMappingException>();
			//act
			act = () => service.Object.FillCosmosCampaign(_defaultCampaignCreateCommand, countryDelegationId);
			///assert
			act.Should().Throw<AutoMapperMappingException>();


			//arrange
			service = CreateDefaultServiceBase(mockFillCosmosCampaign: false);
			service.Setup(p => p.MapCommandToCosmos(It.IsAny<CampaignCreateCommand>())).Throws<Exception>();
			//act
			act = () => service.Object.FillCosmosCampaign(_defaultCampaignCreateCommand, countryDelegationId);
			///assert
			act.Should().Throw<Exception>();

		}
		[Fact]
        public void MapCommandToCosmos_WithCampaignCreateCommand_ShouldReturnCosmosCampaign()
        {
            //Arrange            
            var service = CreateDefaultServiceBase();

            //Act
            var result = service.Object.MapCommandToCosmos(_defaultCampaignCreateCommand);
            //Assert            
            result.Should().NotBeNull();
            result.Should().BeOfType(typeof(Campaign));
        }
        [Fact]
        public void MapCommandToCosmos_WithDraftCampaignCreateCommand_ShouldReturnCosmosDraftCampaign()
        {
            //Arrange            
            var service = CreateDefaultServiceBase();
            var draftCampaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign("1", "ES", "LDA", true);
            draftCampaignCreateCommand.Metadata.FinancialInfo = _fixture.Create<FinancialInfoCommand>();
            draftCampaignCreateCommand.Metadata.Vehicle.CustomAttributes =
			[
				_fixture.Create<CustomAttributeCommand>()
            ];
            draftCampaignCreateCommand.Metadata.Vehicle.ConditionMaintenanceInfo = _fixture.Create<ConditionMaintenanceInfoCommand>();

			draftCampaignCreateCommand.Metadata.Vehicle.BatteryInformation = _fixture.Create<BatteryInformationCommand>();
			//Act
			var result = service.Object.MapCommandToCosmos(draftCampaignCreateCommand);
            //Assert            
            result.Should().NotBeNull();
            result.Draft.Should().Be(draftCampaignCreateCommand.Draft ?? false);

			//arrange argumentnullexceptions
			//Act
			Action act = () => service.Object.MapCommandToCosmos(null);
            //assert
            act.Should().Throw<ArgumentNullException>();


			//arrange
			draftCampaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign("1", "ES", "LDA", true);
            draftCampaignCreateCommand.Metadata = null;
			//Act
			act = () => service.Object.MapCommandToCosmos(draftCampaignCreateCommand);
			//assert
			act.Should().Throw<ArgumentNullException>();

			//arrange
			draftCampaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign("1", "ES", "LDA", true);
			draftCampaignCreateCommand.Metadata.Vehicle = null;
			//Act
			act = () => service.Object.MapCommandToCosmos(draftCampaignCreateCommand);
			//assert
			act.Should().Throw<ArgumentNullException>();
		}

        [Fact]
        public void FillAllPricingsData_WithWrongCountry_ShouldThrowException()
        {
            //Arrange
            var campaign = new Campaign()
            {
                Currency = "€",
                Pricings = new List<Pricing>()
                {
                    new Pricing()
                    {
                        PricingId = "1",
                        YearKms = "100",
                        TermInMonths = "10"
                    }
                },
                LoanPrices = new List<LoanPrice>()
                {
                    new LoanPrice()
                    {
                        PricingId = "2",
                        TermInMonths = "10"
                    }
                },
                SalePrices = new List<SalePrice>()
                {
                    new SalePrice()
                    {
                        PricingId = "3",
                        Price=100
                    }
                }
            };
            var cd = new List<CountryDelegationSecurityData> { new CountryDelegationSecurityData() };
            CampaignData campaignData = new CampaignData(1, "test", "test", 1, false, DateTime.Now, DateTime.Now, "", true, cd, InfrastructureConstants.EUR);
            campaignData.CampaignGroup = new CampaignData.CampaignGroupData(null, false, false, null, null);
            var service = CreateDefaultServiceBase(mockFillAllPricings: false);
            //Act
            service.Object.FillAllPricingsData(campaign, campaignData);
            //Assert 
            var pricingGroups = campaignData.CampaignGroup.PricingGroups;
            pricingGroups.Should().HaveCount(campaign.Pricings.Count + campaign.LoanPrices.Count + campaign.SalePrices.Count, "total sum of the three");
            pricingGroups.Where(p => p.FinanceMode == FinanceModes.leasing).Should().HaveCount(campaign.Pricings.Count);
            pricingGroups.Where(p => p.FinanceMode == FinanceModes.cash).Should().HaveCount(campaign.SalePrices.Count);
            pricingGroups.Where(p => p.FinanceMode == FinanceModes.loan).Should().HaveCount(campaign.LoanPrices.Count);
            pricingGroups.Where(p => p.FinanceMode == FinanceModes.leasing).Select(x => x.PricingId).Should().BeEquivalentTo("1");
            pricingGroups.Where(p => p.FinanceMode == FinanceModes.cash).Select(x => x.PricingId).Should().BeEquivalentTo("3");
            pricingGroups.Where(p => p.FinanceMode == FinanceModes.loan).Select(x => x.PricingId).Should().BeEquivalentTo("2");


			//act with null
			Action act = () => service.Object.FillAllPricingsData(campaign, null);
            act.Should().Throw<ArgumentNullException>();

		}

        [Fact]
        public async Task ValidateCampaign_WithCorrectValidation_ShouldReturnTrue()
        {
            //Arrange                               
            var _campaignServiceBase = CreateDefaultServiceBase(mockValidateCampaignCommands: true);
            var command = CampaignCommandsFactory.FillCampaignModelCreationCommand(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList());
            command.SecondaryMarketplaces = new List<string>() { "Mock" };
			//Act
			var result = await _campaignServiceBase.Object.ValidateCampaign(command);
            //Assert 
            result.Result.Should().Be(true);
        }

        [Fact]
        public async Task ValidateCampaign_WithErrorsValidation_ShouldReturnFalse()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase(mockValidateCampaignCommands: false);

            //Act
            var result = await _campaignServiceBase.Object.ValidateCampaign(CampaignCommandsFactory.FillCampaignModelCreationCommand(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()));
            //Assert 
            result.Result.Should().Be(false);
        }

        [Fact]
        public async Task ValidateMetadata_WithCorrectValidation_ShouldReturnTrue()
        {
            //Arrange                               
            var _campaignServiceBase = CreateDefaultServiceBase(mockValidateMetadataCommands: true);

            //Act
            var result = await _campaignServiceBase.Object.ValidateCampaign(CampaignCommandsFactory.FillCampaignModelCreationCommand(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()));
            //Assert 
            result.Result.Should().Be(true);
        }


        [Fact]
        public void ValidateCampaign_WithNoPricingInValidateCampaignCommands_ShouldReturnArgumentNullException()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();

            //Act
            Func<Task> act = async () => await _campaignServiceBase.Object.ValidateCampaign(CampaignCommandsFactory.FillCampaignModelCreationCommand(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()));

            //Assert 
            act.Should().ThrowAsync<ArgumentNullException>();
        }

        [Fact]
        public void ValidateCampaign_WithBadCheckPlateNumber_ShouldThrowPlateNumberConflictException()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase(mockCheckPlateNumber: false);
            _campaignServiceBase.Setup(p => p.CheckPlateNumber(It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns("Omega");
            Dictionary<string, List<string>> errorDescription = new Dictionary<string, List<string>>();

            //Act                        
            Func<Task> act = async () => await _campaignServiceBase.Object.ValidateCampaign(CampaignCommandsFactory.FillCampaignModelCreationCommand(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()));

            //Assert 
            act.Should().ThrowAsync<PlateNumberConflictException>();
        }
        [Fact]
        public async Task ValidateCampaign_WithValidateImages_ShouldReturnTrue()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase(mockValidateImages: true);
            //_campaignImagesService.Setup(p => p.ValidateCampaignImages(It.IsAny<CampaignModelCreationDTO>(), It.IsAny<Dictionary<string, List<string>>>(), It.IsAny<bool>())).ReturnsAsync(true);

            //Act
            var result = await _campaignServiceBase.Object.ValidateCampaign(CampaignCommandsFactory.FillCampaignModelCreationCommand(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()));

            //Assert 
            result.Result.Should().Be(true);
        }

        [Fact]
        public async Task ValidateCampaignMetadata_WithAllCorrect_ShouldReturnTrueAsync()
        {
            //Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();

            //Act
            var result = await _campaignServiceBase.Object.ValidateCampaignMetadata(new ValidateCampaignMetadataCommand(CampaignCommandsFactory.FillCampaignModificationDTO(), FillCampaign(), "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES"));

            //Assert 
            result.Should().Be(true);


			//Arrange
			_campaignServiceBase = CreateDefaultServiceBase();
			var command = new ValidateCampaignMetadataCommand(CampaignCommandsFactory.FillCampaignModificationDTO(), FillCampaign(), "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES");
            command.Errors = null;

			//Act
			result = await _campaignServiceBase.Object.ValidateCampaignMetadata(command);

			//Assert 
			result.Should().Be(true);



            //arrange 
            command = new ValidateCampaignMetadataCommand(CampaignCommandsFactory.FillCampaignModificationDTO(), FillCampaign(), "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES");
            //act
            command.CampaignModel.I18NItems = null;
			Func<Task> act = async () => await _campaignServiceBase.Object.ValidateCampaignMetadata(command);
            //assert
            await act.Should().ThrowAsync<ArgumentNullException>();


            //arrange 
            command = new ValidateCampaignMetadataCommand(CampaignCommandsFactory.FillCampaignModificationDTO(), FillCampaign(), "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES");
			//act
			command.CampaignCosmos = null;
			act = async () => await _campaignServiceBase.Object.ValidateCampaignMetadata(command);
			//assert
			await act.Should().ThrowAsync<ArgumentNullException>();



			//arrange 
			command = new ValidateCampaignMetadataCommand(CampaignCommandsFactory.FillCampaignModificationDTO(), FillCampaign(), "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES");
            _countryDelegationRepository.Setup(p => p.GetByIdWithCountry(It.IsAny<int>())).Throws<Exception>();
			//act
			command.CampaignCosmos = null;
			act = async () => await _campaignServiceBase.Object.ValidateCampaignMetadata(command);
			//assert
			await act.Should().ThrowAsync<Exception>();

		}
        [Fact]
        public void ValidateCampaignMetadata_WithBadPlateNumber_ShouldReturnPlateNumberConflictException()
        {
            //Arrange
            var _campaignServiceBase = CreateDefaultServiceBase(mockCheckPlateNumber: false);
            _campaignServiceBase.Setup(p => p.CheckPlateNumber(It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns("Omega");

            //Act
            Func<Task> act = async () => await _campaignServiceBase.Object.ValidateCampaignMetadata(new ValidateCampaignMetadataCommand(CampaignCommandsFactory.FillCampaignModificationDTO(), FillCampaign(), "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES"));

            //Assert 
            act.Should().ThrowAsync<PlateNumberConflictException>();
        }

        [Fact]
        public async Task ValidateCampaignMetadata_WithNewLocaleDifferentFromTheExistingOnes_ShouldReturnFalse()
        {
            //Arrange
            Dictionary<string, List<string>> errors = new Dictionary<string, List<string>>()
            {
            };
            var existingCampaign = FillCampaign();
            existingCampaign.I18NItems.FirstOrDefault().Locale = "es-ES";

            var campaignModification = CampaignCommandsFactory.FillCampaignModificationDTO();
            campaignModification.I18NItems.FirstOrDefault().Locale = "fr-FR";

            var _campaignServiceBase = CreateDefaultServiceBase(mockValidateValidValues: false);

            //Act
            var result = await _campaignServiceBase.Object.ValidateCampaignMetadata(new ValidateCampaignMetadataCommand(campaignModification, existingCampaign, "ES", 5, "123456", new ValidationResultObject() { ErrorDescription = new Dictionary<string, List<string>>() }, "ES"));
            //Assert 
            result.Should().BeFalse();

        }
        [Fact]
        public async Task ValidateCampaignMetadata_WithValidateValidValuesWithErrors_ShouldReturnFalse()
        {
            //Arrange
            Dictionary<string, List<string>> errors = new Dictionary<string, List<string>>()
            {
            };
            var existingCampaign = FillCampaign();
            existingCampaign.I18NItems.FirstOrDefault().Locale = "es-ES";

            var campaignModification = CampaignCommandsFactory.FillCampaignModificationDTO();
            campaignModification.I18NItems.FirstOrDefault().Locale = "fr-FR";

            var _campaignServiceBase = CreateDefaultServiceBase(mockValidateValidValues: false);

            //Act
            errors.Add("Other", null);
            var result = await _campaignServiceBase.Object.ValidateCampaignMetadata(new ValidateCampaignMetadataCommand(campaignModification, existingCampaign, "ES", 5, "123456",
                new ValidationResultObject()
                {
                    ErrorDescription = errors
                }, "ES"));
            //Assert 
            result.Should().BeFalse();
            errors.Should().NotBeEmpty();

        }

        [Fact]
        public async Task ValidateCampaignCreateCommandValidValues_WithMarketplaces_ShouldValidateCampaignData()
        {
            //Arrange
            Dictionary<string, List<string>> errors = new Dictionary<string, List<string>>()
            {
            };
            CampaignCreateCommand campaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign("1", "ES", "LDA");

            campaignCreateCommand.SecondaryMarketplaces = new List<string>()
            {
                "CMS"
            };
            var campaignValidationService = CreateDefaultCampaignValidationService(mockValidateMetadata: true);

            //Act            
            await campaignValidationService.Object.ValidateValidValues(campaignCreateCommand, "ES", "123456", null, errors);

            //Assert
            campaignValidationService.Verify(p => p.ValidateData(It.IsAny<CampaignCreateCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Exactly(campaignCreateCommand.SecondaryMarketplaces.Count + 1));
        }

        [Fact]
        public async Task ValidateMetadataCommandValidValues_WithMarketplace_ShouldValidateMetadata()
        {
            //Arrange
            Dictionary<string, List<string>> errors = new Dictionary<string, List<string>>()
            {
            };
            var vehicleSKUCommand = new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null);
            var vehicle = VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: vehicleSKUCommand);
            var metadataCommand = MetadataCommandFactory.GetMetadataCommand(vehicle: vehicle);
            var campaignValidationService = CreateDefaultCampaignValidationService();

            //Act            
            await campaignValidationService.Object.ValidateMetadataValidValues(metadataCommand, "ES", new List<string> { "LDA" }, "", "", errors);

            //Assert
            campaignValidationService.Verify(p => p.ValidateMetaData(It.IsAny<MetadataCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Exactly(1));
        }


        [Theory]
        [InlineData("CMS", "Mock", false, 1, 1, 0)]
        [InlineData("Mock", "CMS", false, 1, 0, 1)]
        [InlineData("Error", "CMS", true, 1, 0, 1)]
        [InlineData("Mock", "Error", true, 1, 0, 1)]
        [InlineData("Mock", "LDA", false, 2, 0, 0)]
        public async Task ValidateMarketplaceIds_WithNoValidCD_ShouldBeKo(string mkP, string mkS, bool withError, int numberCD, int errorPrimary, int errorSecondary)
        {
            //Arrange - Mock ok, CMS ko, LDA ok
            Mock<ICountryDelegationRepository> countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            countryDelegationRepository.Setup(p => p.GetCountryDelegationByMarketplaceId("Mock", It.IsAny<string>(), It.IsAny<bool>())).Returns(new CountryDelegationSecurityData()
            {
                Id = 5,
            });

            countryDelegationRepository.Setup(p => p.GetCountryDelegationByMarketplaceId("CMS", It.IsAny<string>(), It.IsAny<bool>())).Returns((CountryDelegationSecurityData)null);

            countryDelegationRepository.Setup(p => p.GetCountryDelegationByMarketplaceId("LDA", It.IsAny<string>(), It.IsAny<bool>())).Returns(new CountryDelegationSecurityData()
            {
                Id = 8
            });
            countryDelegationRepository.Setup(p => p.GetCountryDelegationByMarketplaceId("Error", It.IsAny<string>(), It.IsAny<bool>())).Throws<Exception>();

            var service = CreateDefaultServiceBase(campaignCountryDelegationParam: countryDelegationRepository);

            List<string> secondaryErrors = new List<string>();
            List<string> primaryErrors = new List<string>();
            List<CountryDelegationSecurityData> countryDelegations = new List<CountryDelegationSecurityData>();
            for (int i = 0; i < errorSecondary; i++) { secondaryErrors.Add("item_" + i.ToString()); };
            for (int i = 0; i < errorPrimary; i++) { primaryErrors.Add("item_" + i.ToString()); };
            for (int i = 0; i < numberCD; i++) { countryDelegations.Add(new CountryDelegationSecurityData()); };

            if (withError)
            {
                _campaignValidationService.Setup(p => p.ValidateMarketplaceIdsAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<List<string>>(), It.IsAny<List<string>>())).Throws<Exception>();
                //Act
                Func<Task> act = async () => await service.Object.ValidateMarketplaceIdsAsync(mkP, "ES", "ES", new List<string>() { mkS }, secondaryErrors, primaryErrors);
                //Assert
                await act.Should().ThrowAsync<Exception>($"{mkP} {mkS} WithError {withError} Should have EP:{errorPrimary} ES:{errorSecondary} and CD:{numberCD}");
            }
            else
            {
                _campaignValidationService.Setup(p => p.ValidateMarketplaceIdsAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<List<string>>(), It.IsAny<List<string>>())).ReturnsAsync((countryDelegations, new CampaignMarketplaceValidationErrors(primaryErrors, secondaryErrors)));
                //Act
                var result = await service.Object.ValidateMarketplaceIdsAsync(mkP, "ES", "ES", new List<string>() { mkS }, secondaryErrors, primaryErrors);
                //Assert
                result.Item1.Should().HaveCount(numberCD);
                result.Item2.PrimaryErrors.Should().HaveCount(errorPrimary, $"{mkP} {mkS} WithError {withError} Should have EP:{errorPrimary} ES:{errorSecondary} and CD:{numberCD}");
                result.Item2.SecondaryErrors.Should().HaveCount(errorSecondary);
            }
        }
        [Fact]
        public void ConvertListToString_WithData_ShouldWork()
        {
            //act
            var data = CampaignService.ConvertListToString(_fixture.Create<Dictionary<string, List<string>>>());
            //assert
            data.Should().NotBeEmpty();
		}
		[Fact]
        public void ProcessLaunchDueDate_WithNoData_ShouldBeOk()
        {

            //Arrange
            List<CampaignSQL> newCampaigns = null;
            List<CampaignSQL> expiredCampaigns = null;
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Returns(false);
            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //Act
            var result = service.Object.ProcessLaunchDueDate();
            //Assert
            result.Item1.Should().BeTrue();


            //arrange error in GetCampaignsByDueLaunch
            campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Throws<Exception>();
			service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //act
			Action act = () => service.Object.ProcessLaunchDueDate();
            //assert
            act.Should().Throw<Exception>();


            //arrange error in GetCampaignsByDueLaunch
            newCampaigns = new List<CampaignSQL>()
            {
                new()
                {
                    CampaignGroup = new CampaignGroupSQL()
                    {
                        Id = 1
                    }
                }
            };
			campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Returns(true);
            Mock<ICampaignGroupCountryDelegationRepository> _campaignGroupCountryDelegationRepositoryAux = new();
			_campaignGroupCountryDelegationRepositoryAux.Setup(p => p.UpdateStatusByLaunchDate(It.IsAny<List<int>>())).Throws<Exception>();
			service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos, campaignGroupCDRepoParam: _campaignGroupCountryDelegationRepositoryAux);
			//act
			act = () => service.Object.ProcessLaunchDueDate();
			//assert
			act.Should().Throw<Exception>();
			
		}
		[Fact]
        public void ProcessLaunchDueDate_WithNewCampaigns_ShouldCallRepository()
        {

            //Arrange
            List<CampaignSQL> newCampaigns = new List<CampaignSQL>() { CampaignTestFactory.FillCampaignSQL() };
            List<CampaignSQL> expiredCampaigns = null;
            newCampaigns = new List<CampaignSQL>() { CampaignTestFactory.FillCampaignSQL() };
            expiredCampaigns = null;
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            Mock<ICampaignGroupCountryDelegationRepository> campaignGroupCDRepoAux = new Mock<ICampaignGroupCountryDelegationRepository>();
            campaignGroupCDRepoAux.Setup(p => p.UpdateStatusByLaunchDate(It.IsAny<List<int>>()));
            campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Returns(true);
            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos, campaignGroupCDRepoParam: campaignGroupCDRepoAux);
            //Act
            var result = service.Object.ProcessLaunchDueDate();
            //Assert
            result.Item1.Should().BeTrue();
            campaignGroupCDRepoAux.Verify(p => p.UpdateStatusByLaunchDate(It.IsAny<List<int>>()), Times.Once, "Correct");



            //Arrange
            campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignGroupCDRepoAux = new Mock<ICampaignGroupCountryDelegationRepository>();
            campaignGroupCDRepoAux.Setup(p => p.UpdateStatusByLaunchDate(It.IsAny<List<int>>())).Throws<Exception>();
            campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Returns(true);
            service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos, mockCancelCampaign: false, campaignGroupCDRepoParam: campaignGroupCDRepoAux);
            //Act
            Action act = () => service.Object.ProcessLaunchDueDate();
            //Assert
            act.Should().Throw<Exception>();
            campaignGroupCDRepoAux.Verify(p => p.UpdateStatusByLaunchDate(It.IsAny<List<int>>()), Times.Once, "With exception");
        }
        [Theory]
        [InlineData(CancelCampaignResultEnum.Ok, "CampaignCancellation")]
        [InlineData(CancelCampaignResultEnum.AlreadyRequested, "Warning")]
        [InlineData(CancelCampaignResultEnum.WrongStatus, "Warning")]
        [InlineData(CancelCampaignResultEnum.Error, "Error")]
        [InlineData(CancelCampaignResultEnum.NotFound, "Error")]

        public void ProcessLaunchDueDate_WithExpiredCampaign_ShouldWriteLogAccordingCancelCampaignResult(CancelCampaignResultEnum cancelResult2, string logTypeWritten)
        {
            CancelCampaignResult cancelResult = new CancelCampaignResult(cancelResult2, null);
            //Arrange
            LogCodes logCodes = LogCodes.CampaignCancellation;
            switch (logTypeWritten)
            {
                case "Warning":
                    logCodes = LogCodes.Warning;
                    break;
                case "Error":
                    logCodes = LogCodes.Error;
                    break;
                default:
                    logCodes = LogCodes.CampaignCancellation;
                    break;
            }


            List<CampaignSQL> newCampaigns = null;
            List<CampaignSQL> expiredCampaigns = new List<CampaignSQL>() { CampaignTestFactory.FillCampaignSQL() };
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Returns(true);

            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));

            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos, mockCancelCampaign: false);
            service.Setup(p => p.CancelCampaign(It.IsAny<CancelCampaignCommand>())).ReturnsAsync((cancelResult, new Dictionary<string, List<int>>()));
            //Act
            var result = service.Object.ProcessLaunchDueDate();
            //Assert
            result.Item1.Should().BeTrue();
            service.Verify(p => p.CancelCampaign(It.IsAny<CancelCampaignCommand>()), Times.Once);
            _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), logCodes, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once, "Ok is CampaignCancellation");

        }
        [Fact]
        public void ProcessLaunchDueDate_WithException_ShouldThrowException()
        {
            //Arrange
            List<CampaignSQL> newCampaigns = null;
            List<CampaignSQL> expiredCampaigns = new List<CampaignSQL>() { CampaignTestFactory.FillCampaignSQL() };
            var campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.GetCampaignsByDueLaunch(out newCampaigns, out expiredCampaigns)).Returns(true);
            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos, mockCancelCampaign: false);
            service.Setup(p => p.CancelCampaign(It.IsAny<CancelCampaignCommand>())).Throws<Exception>();
            //Act
            Action act = () => service.Object.ProcessLaunchDueDate();
            //Assert
            act.Should().Throw<Exception>("Cancel campaign with exception");
            service.Verify(p => p.CancelCampaign(It.IsAny<CancelCampaignCommand>()), Times.Once);
        }
        [Fact]
        public void GetByIdWithStock_WithError_ShouldReturnException()
        {

            //Arrange
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.GetByIdWithStock(It.IsAny<List<string>>())).Returns(new List<CampaignSQL>());
            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //Act
            var result = service.Object.GetByIdWithStock(new List<string>() { "" });
            //Assert
            result.Should().BeEquivalentTo(new List<CampaignSQL>());


            //Arrange
            campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.GetByIdWithStock(It.IsAny<List<string>>())).Throws<Exception>();
            service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //Act
            Action act = () => service.Object.GetByIdWithStock(new List<string>() { "" });
            //Assert
            act.Should().Throw<Exception>();
        }
        [Fact]
        public async Task CampaignCloseOperation_WithWarning_ShouldWriteLog()
        {
            bool applied = false;
            //Arrange
            Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.CloseOperationWithEvolution(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(("", new Dictionary<string, List<int>>(), applied));
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
            var service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //Act
            await service.Object.CampaignCloseOperation(new CampaignTestFactory().FillSimplyCampaignSQL());
            //Assert
            _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);



            //Arrange
            campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.CloseOperationWithEvolution(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(("warning", new Dictionary<string, List<int>>(), applied));
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
            service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //Act
            await service.Object.CampaignCloseOperation(new CampaignTestFactory().FillSimplyCampaignSQL());
            //Assert
            _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.AtLeastOnce);


            //Arrange
            campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            campaignRepos.Setup(p => p.CloseOperationWithEvolution(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).Throws<Exception>();
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
            service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
            //Act
            Func<Task> act = async () => await service.Object.CampaignCloseOperation(new CampaignTestFactory().FillSimplyCampaignSQL());
            await act.Should().ThrowAsync<Exception>();

			//Arrange
			campaignRepos = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
			campaignRepos.Setup(p => p.CloseOperationWithEvolution(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).Throws<ActiveOrdersException>();
			_plasmaLogger = new Mock<IPlasmaLogger>();
			_plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
			service = CreateDefaultServiceBase(campaignRepositoryParam: campaignRepos);
			//Act
			act = async () => await service.Object.CampaignCloseOperation(new CampaignTestFactory().FillSimplyCampaignSQL());
			await act.Should().ThrowAsync<ActiveOrdersException>();
		}
        [Fact]
        public void AllowDuplicatedGroups_WithAmzMock_ShouldReturnFalse()
        {
            var service = CreateDefaultServiceBase(mockAllowDuplicatedGroups: false);
            //Act
            Action act = () => service.Object.AllowDuplicatedGroups(null);
            //Assert
            act.Should().Throw<ArgumentException>();


            //Act
            var result = service.Object.AllowDuplicatedGroups(new CountryDelegationSecurityData()
            {
                MarketplaceType = MarketplaceDelegationFactory.NewAmazonMarketplaceDelegation().MarketplaceTypeComputed
            });
            //Assert
            result.Should().BeFalse("Amz is not allowed");



            //Act
            result = service.Object.AllowDuplicatedGroups(new CountryDelegationSecurityData()
            {
                MarketplaceType = MarketplaceDelegationFactory.NewCMSPartnerMarketplaceDelegation().MarketplaceTypeComputed
            });
            //Assert
            result.Should().BeTrue("Partner is allowed");

        }
        
        [Fact]
        public void GetSimplyCampaignById_ShouldReturnCampaign()
        {
            var campaign = new CampaignTestFactory().FillSimplyCampaignSQL();
            _campaignRepository.Setup(r => r.GetSimplyCampaignById(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>())).Returns(campaign);

            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);


            var result = service.Object.GetSimplyCampaignById("123", "ES", "ES", false, IdType.OmegaId);

            result.Should().Be(campaign);


            _campaignRepository.Setup(r => r.GetSimplyCampaignById(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

			//Act
			result = service.Object.GetSimplyCampaignById("123", "ES", "ES", false, IdType.OmegaId);
            //Assert
            result.Should().BeNull();

		}

        [Fact]
        public void GetCampaignDetailById_ShouldMapCampaignDetail()
        {
            var campaignDetail = new CampaignDetailSQL();

            _campaignRepository.Setup(r => r.CampaignDetailById(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>())).Returns(campaignDetail);

            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);

            var result = service.Object.GetCampaignDetailById("123", "ES", "ES", false, IdType.OmegaId);

            result.Should().Be(campaignDetail);


			_campaignRepository.Setup(r => r.CampaignDetailById(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

			//Act
			result = service.Object.GetCampaignDetailById("123", "ES", "ES", false, IdType.OmegaId);
			//Assert
			result.Should().BeNull();
		}

        [Fact]
        public async Task CreateCampaignAsync_ShouldReturnCampaignId()
        {
            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);

            var result = await service.Object.CreateCampaignAsync(_defaultCampaignCreateCommand);

            result.Should().NotBeNull();
            result.Item1.CampaignId.Should().Be(GetCampaignModel().CampaignId);

            //arrange no countrydelegations
            var data = _defaultCampaignCreateCommand;
            data.CampaignCreationData.CountryDelegations = null;
			//act 
			var act = async () =>  await service.Object.CreateCampaignAsync(_defaultCampaignCreateCommand);
            await act.Should().ThrowAsync<ArgumentNullException>();
		}

        [Fact]
        public void ValidateCampaignCommands_ShouldReturnValidationResult()
        {
            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);

            var result = service.Object.ValidateCampaignCommands(_defaultCampaignCreateCommand);

            result.Should().BeOfType<ValidationResultObject>();
        }

        [Fact]
        public void ValidateMetadataCommand_ShouldReturnValidationResult()
        {
            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository,useBase:true);
            var vehicleSKUCommand = new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null);
            var vehicle = VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: vehicleSKUCommand);
            var metadataCommand = MetadataCommandFactory.GetMetadataCommand(vehicle: vehicle);
			
			var result = service.Object.ValidateMetadataCommand(metadataCommand);

            result.Should().BeOfType<ValidationResultObject>();
        }

        [Fact]
        public void GetLaunchDate_ShouldReturnValidDate()
        {
            var campaignId = "MyId";
            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);
            var launchDate = new DateTime().AddDays(33);

            _campaignRepository.Setup(x => x.GetLaunchDate(campaignId)).Returns(launchDate);


            var result = service.Object.GetLaunchDate(campaignId);

            result.Should().Be(launchDate);
        }

        [Fact]
        public void SetDates_WithItem1True_ShouldAssignDatesToCampaignAndCallToCampaignCosmoServices()
        {
            var dueDate = new DateTime().AddDays(21);
            var launchDate = new DateTime().AddDays(33);
            var command = new DatesModificationCommand("OmegaId", dueDate.ToString(), launchDate.ToString(), DateTime.Now);
            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);
            var response = (true, new Dictionary<string, List<int>>());

            _campaignRepository.Setup(x => x.SetDates(It.IsAny<string>(), It.IsAny<DateTime>(), It.IsAny<DateTime>())).Returns(response);

            var result = service.Object.SetDates(command);

            result.Should().BeEquivalentTo(response);

            _campaignCosmosDBServices.Verify(x => x.SetDates(It.IsAny<string>(), It.IsAny<DateTime>(), It.IsAny<DateTime>()), Times.Once());


            //arrange
            _campaignRepository.Setup(x => x.SetDates(It.IsAny<string>(), It.IsAny<DateTime>(), It.IsAny<DateTime>())).Throws<Exception>();
            var act = () => service.Object.SetDates(command);
            act.Should().Throw<Exception>();
		}

        [Fact]
        public void SetDates_WithItem1False_ShouldAssignDatesToCampaignShouldNotCallToCampaignCosmoServices()
        {
            var dueDate = new DateTime().AddDays(21);
            var launchDate = new DateTime().AddDays(33);
            var command = new DatesModificationCommand("OmegaId", dueDate.ToString(), launchDate.ToString(), DateTime.Now);
            var service = CreateDefaultServiceBase(campaignRepositoryParam: _campaignRepository);
            var response = (false, new Dictionary<string, List<int>>());

            _campaignRepository.Setup(x => x.SetDates(It.IsAny<string>(), It.IsAny<DateTime>(), It.IsAny<DateTime>())).Returns(response);

            var result = service.Object.SetDates(command);

            result.Should().BeEquivalentTo(response);

            _campaignCosmosDBServices.Verify(x => x.SetDates(It.IsAny<string>(), It.IsAny<DateTime>(), It.IsAny<DateTime>()), Times.Never());
        }

        #region Create commands tests
        [Fact]
        public void FillCampaignCreateCommand_WithCorrectData_ShouldReturnCampaignCreateCommand()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase(mockCheckPlateNumber: false);
            var owner = "ES";
            var campaignModelCreationDTO = CampaignCommandsFactory.FillCampaignModelCreation(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList());

            //Act                        
            var result = _campaignServiceBase.Object.FillCampaignCreateCommand(campaignModelCreationDTO, owner);

            //Assert 
            result.Should().BeOfType(typeof(CampaignCreateCommand));
        }

        [Fact]
        public void FillCampaignCreateCommand_WithNullData_ShouldReturnArgumentNullException()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase(mockCheckPlateNumber: false);
            var owner = "ES";

            //Act                        
            Action act = () => _campaignServiceBase.Object.FillCampaignCreateCommand(null, owner);

            //Assert 
            act.Should().Throw<ArgumentException>();
        }

        [Fact]
        public void CreateMetadataCommand_WithNullData_ShouldReturnMetadataCommand()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            var campaignModelCreationDTO = CampaignCommandsFactory.FillCampaignModelCreation(pricingCampaignModels: PricingCreateCommandFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList());

            //Act                                    
            var result = _campaignServiceBase.Object.CreateMetadataCommand(campaignModelCreationDTO);

            //Assert 
            result.Should().BeOfType(typeof(MetadataCommand));
        }

        [Fact]
        public void CreateMetadataCommand_WithcampaignModelNull_ShouldReturnArgumentNullException()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();

            //Act                                    
            Action act = () => _campaignServiceBase.Object.CreateMetadataCommand(null);

            //Assert 
            act.Should().Throw<ArgumentNullException>();
        }

        [Fact]
        public void CreateMetadataCommand_WithI18NItemsNull_ShouldReturnArgumentNullException()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            var campaignModelCreationDTO = new CampaignModelCreationDTO()
            {
                I18NItems = new List<I18nItemsCreationModel>()
            };

            //Act                                    
            Action act = () => _campaignServiceBase.Object.CreateMetadataCommand(campaignModelCreationDTO);

            //Assert 
            act.Should().Throw<ArgumentNullException>();
        }

        [Fact]
        public void CreateCustomAttributeCommand_WithData_ShouldReturnCustomAttributeCommandList()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            var customAttributesModelList = new List<CustomAttributeModel>()
            {
                new CustomAttributeModel() { Key = "key", Value = "value"}
            };
            //Act                                    
            var result = _campaignServiceBase.Object.CreateCustomAttributeCommand(customAttributesModelList);
            //Assert 
            result.Should().BeOfType(typeof(List<CustomAttributeCommand>));

            // Arrange            
            customAttributesModelList = null;
            //Act                                    
            result = _campaignServiceBase.Object.CreateCustomAttributeCommand(customAttributesModelList);
            //Assert 
            result.Should().BeOfType(typeof(List<CustomAttributeCommand>));
        }

        [Fact]
        public void CreateConditionMaintenanceInfoCommand_WithData_ShouldReturnConditionMaintenanceInfoCommand()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            var maintenanceInfoModelList = new List<MaintenanceInfoModel>()
            {
                new MaintenanceInfoModel() { }
            };
            //Act                                    
            var result = _campaignServiceBase.Object.CreateConditionMaintenanceInfoCommand(maintenanceInfoModelList);
            //Assert 
            result.Should().BeOfType(typeof(ConditionMaintenanceInfoCommand));

            // Arrange            
            maintenanceInfoModelList = null;
            //Act                                    
            result = _campaignServiceBase.Object.CreateConditionMaintenanceInfoCommand(maintenanceInfoModelList);
            //Assert 
            result.Should().BeOfType(typeof(ConditionMaintenanceInfoCommand));
        }

        [Fact]
        public void CreateImageCommmand_WithData_ShouldReturnImageCreateCommand()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            var imagesModelsList = new List<ImageModelCreationDTO>()
            {
                new ImageModelCreationDTO() { }
            };
            //Act                                    
            var result = _campaignServiceBase.Object.CreateImageCommmand(imagesModelsList, imagesModelsList, "ES", null, null);
            //Assert 
            result.Should().BeOfType(typeof(ImageCreateCommand));

            // Arrange            
            imagesModelsList = null;
            //Act                                    
            result = _campaignServiceBase.Object.CreateImageCommmand(imagesModelsList, imagesModelsList, "ES", null, null);
            //Assert 
            result.Should().BeOfType(typeof(ImageCreateCommand));
        }

        [Fact]
        public void CreatePricingCommand_WithData_ShouldReturnPricingCreateCommand()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            List<ServiceRatesModel> serviceRates = new List<ServiceRatesModel>();
            var pricingCampaignModelList = new List<PricingCampaignModel>()
            {
                new PricingCampaignModel()
                {
                    ServiceRates = serviceRates
                }
            };
            var salePriceModelList = new List<SalePriceModel>()
            {
                new SalePriceModel() { }
            };
            var loanPriceModelList = new List<LoanPriceModel>()
            {
                new LoanPriceModel()
                {
                    ServiceRates = serviceRates
                }
            };
            //Act                                    
            var result = _campaignServiceBase.Object.CreatePricingCommand(pricingCampaignModelList, salePriceModelList, loanPriceModelList, "LDA", "1", new List<string>() { "CMS" });
            //Assert 
            result.Should().BeOfType(typeof(PricingCreateCommand));

            // Arrange            
            pricingCampaignModelList = null;
            salePriceModelList = null;
            loanPriceModelList = null;
            //Act                                    
            result = _campaignServiceBase.Object.CreatePricingCommand(pricingCampaignModelList, salePriceModelList, loanPriceModelList, "LDA", "1", new List<string>() { "CMS" });
            //Assert 
            result.Should().BeOfType(typeof(PricingCreateCommand));
        }

        [Fact]
        public void CreatePricingModifyCommand_WithData_ShouldReturnPricingModifyCommand()
        {
            // Arrange
            var _campaignServiceBase = CreateDefaultServiceBase();
            var pricingCampaignModelList = new List<PricingCampaignModel>()
            {
                new PricingCampaignModel() { }
            };
            var salePriceModelList = new List<SalePriceModel>()
            {
                new SalePriceModel() { }
            };
            var loanPriceModelList = new List<LoanPriceModel>()
            {
                new LoanPriceModel() { }
            };
            //Act                                    
            var result = _campaignServiceBase.Object.CreatePricingModifyCommand(pricingCampaignModelList, salePriceModelList, loanPriceModelList, null, null);
            //Assert 
            result.Should().BeOfType(typeof(PricingModifyCommand));

            // Arrange            
            pricingCampaignModelList = null;
            salePriceModelList = null;
            loanPriceModelList = null;
            //Act                                    
            result = _campaignServiceBase.Object.CreatePricingModifyCommand(pricingCampaignModelList, salePriceModelList, loanPriceModelList, null, null);
            //Assert 
            result.Should().BeOfType(typeof(PricingModifyCommand));
        }

        #endregion

        private Mock<CampaignService> CreateDefaultServiceBase(Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepositoryParam = null,
                                                               Mock<IOwnerRepository> ownerRepoParam = null,
                                                               Mock<ICampaignCosmosDBServices> campaignCosmosServiceParam = null,
                                                               Mock<ICountryRepository> countryRepositoryParam = null,
                                                               Mock<ICampaignGroupCountryDelegationRepository> campaignGroupCDRepoParam = null,
                                                               Mock<ICountryDelegationRepository> campaignCountryDelegationParam = null,
                                                               bool mockAllowDuplicatedGroups = true,
                                                               bool mockFillCosmosCampaign = true,
                                                               bool mockFillCampaignData = true,
                                                               bool mockCreateCampaignSQL = true,
                                                               bool mockCreateCampaignCosmos = true,
                                                               bool mockFillReturnCampaign = true,
                                                               bool mockCheckPlateNumber = true,
                                                               bool mockValidateCampaignCommands = true,
                                                               bool mockValidateMetadataCommands = true,
                                                               bool mockValidateImages = true,
                                                               bool mockValidateConditionTypeJustOnePrice = true,
                                                               bool mockValidateValidValues = true,
                                                               bool mockCancelCampaign = true,
                                                               bool mockFillAllPricings = true, 
                                                               bool useBase = false)
        {
            StockCampaingLog stockLog = new StockCampaingLog(new CampaignSQL() { Id = 1 }, 1, DateTime.Now, "1", Ald.Omega.Dispatcher.Domain.Enums.ChangeStockReasonEnum.NewOrder, "reason");
            string stockError = string.Empty;

            _countryRepository.Setup(p => p.GetCountryByCountryCode(It.IsAny<string>(), It.IsAny<string>())).Returns(new CountrySQL() { Id = 5 });

            _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(new Campaign());
            _campaignCosmosDBServices.Setup(p => p.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(new Campaign());

            _campaignCosmosDBServices.Setup(p => p.CreateCampaignIfNotExistAsync(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(FillCampaign());

            _campaignCosmosDBServices.Setup(p => p.AddCreateDataForAllImagesFromCampaign(It.IsAny<Campaign>()));

            var ownerObj = new OwnerSQL("ES", "ES", "ES", "ES", "ES");
            ownerObj.SetCountryDelegations(new List<CountryDelegationSQL>() { new CountryDelegationSQL() });
            _ownerRepository.Setup(p => p.GetOwnerByCountryCode(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>())).ReturnsAsync(ownerObj);

            _campaignRepository.Setup(p => p.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(CampaignTestFactory.FillCampaignSQL());

            var campaignGroupExist = CampaignTestFactory.FillCampaignGroupExists();
            campaignGroupExist.CampaignsActive = false;

            _campaignRepository.Setup(p => p.GetCampaignGroupByGroup(It.IsAny<CampaignData.CampaignGroupData>(), It.IsAny<string>())).Returns(campaignGroupExist);

            _campaignRepository.Setup(p => p.AddWithEvolution(It.IsAny<CampaignData>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<int?>())).Returns((CampaignTestFactory.FillCampaignSQL(), new Dictionary<string, List<int>>()));

            Mock<IBatchServiceBusSender> _batchServiceBusSender = new Mock<IBatchServiceBusSender>();
            Mock<IBatchRepository> _batchRepository = new Mock<IBatchRepository>();

            Mock<IValidator<CampaignCreateCommand>> _campaignValidator = new Mock<IValidator<CampaignCreateCommand>>();
            Mock<IValidator<MetadataCommand>> _campaignMetadataValidator = new Mock<IValidator<MetadataCommand>>();

            _campaignMetadataValidator.Setup(p => p.Validate(It.IsAny<MetadataCommand>())).Returns(new FluentValidation.Results.ValidationResult());

			var _campaignServiceBase = new Mock<CampaignService>(
                                        campaignRepositoryParam?.Object ?? _campaignRepository.Object,
                                        ownerRepoParam?.Object ?? _ownerRepository.Object, campaignCosmosServiceParam?.Object ?? _campaignCosmosDBServices.Object,
                                                    _plasmaLogger.Object,
                                                    _mapper.Object,
                                                    campaignCountryDelegationParam?.Object ?? _countryDelegationRepository.Object,
                                                    _imageHelper.Object,
                                                    _azureStorageConfig.Object,
                                                    _localizerFactory,
                                                    _campaignGroupRepository.Object,
                                                    null,
                                                    _settings.Object,
                                                    _httpClientFactory.Object,
                                                    _serviceSettings,
                                                    _campaignUnitOfWork.Object, campaignGroupCDRepoParam?.Object ?? _campaignGroupCountryDelegationRepository.Object, countryRepositoryParam?.Object ?? _countryRepository.Object,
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

            _campaignServiceBase.Setup(p => p.SelectMutex(It.IsAny<string>())).Returns(new SemaphoreSlim(1, 1));

			if (!useBase)
			{
				if (mockAllowDuplicatedGroups)
					_campaignServiceBase.Setup(x => x.AllowDuplicatedGroups(It.IsAny<CountryDelegationSecurityData>())).Returns(true);

				if (mockFillCosmosCampaign)
					_campaignServiceBase.Setup(x => x.FillCosmosCampaign(It.IsAny<CampaignCreateCommand>(), It.IsAny<int>())).Returns(FillCampaign());

				if (mockFillCampaignData)
					_campaignServiceBase.Setup(x => x.FillCampaignData(It.IsAny<CampaignCreateCommand>(), It.IsAny<Campaign>(), It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<string>(), It.IsAny<string>())).Returns(CampaignTestFactory.FillCampaignData());

				if (mockCreateCampaignSQL)
					_campaignServiceBase.Setup(p => p.CreateCampaignSQL(It.IsAny<CampaignData>(), It.IsAny<List<CountryDelegationSecurityData>>(), It.IsAny<CampaignCreateCommand>(), It.IsAny<bool>(), It.IsAny<int?>()));

				if (mockCreateCampaignCosmos)
					_campaignServiceBase.Setup(p => p.CreateCampaignCosmosAsync(It.IsAny<CampaignCreateCommand>(), It.IsAny<CampaignSQL>(), It.IsAny<Campaign>())).ReturnsAsync(FillCampaign());

				if (mockFillReturnCampaign)
					_campaignServiceBase.Setup(x => x.FillReturnCampaign(It.IsAny<CampaignCreateCommand>(), It.IsAny<CampaignSQL>(), It.IsAny<Campaign>())).Returns(GetCampaignModel());

				if (mockFillAllPricings)
                _campaignServiceBase.Setup(p => p.FillAllPricingsData(It.IsAny<Campaign>(), It.IsAny<CampaignData>()));
           
                if (mockValidateCampaignCommands)
                {
                    _campaignServiceBase.Setup(p => p.ValidateCampaignCommands(It.IsAny<CampaignCreateCommand>())).Returns(new ValidationResultObject() { Result = true, ErrorDescription = new Dictionary<string, List<string>>() });
                }
                else
                {
                    _campaignServiceBase.Setup(p => p.ValidateCampaignCommands(It.IsAny<CampaignCreateCommand>())).Returns(new ValidationResultObject() { Result = false, ErrorDescription = new Dictionary<string, List<string>>() });
                }

                if (mockValidateMetadataCommands)
                {
                    _campaignServiceBase.Setup(p => p.ValidateMetadataCommand(It.IsAny<MetadataCommand>())).Returns(new ValidationResultObject() { Result = true, ErrorDescription = new Dictionary<string, List<string>>() });
                }
                else
                {
                    _campaignServiceBase.Setup(p => p.ValidateMetadataCommand(It.IsAny<MetadataCommand>())).Returns(new ValidationResultObject() { Result = false, ErrorDescription = new Dictionary<string, List<string>>() });
                }
				if (mockCheckPlateNumber)
					_campaignServiceBase.Setup(p => p.CheckPlateNumber(It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns("");

				if (mockCancelCampaign)
					_campaignServiceBase.Setup(p => p.CancelCampaign(It.IsAny<CancelCampaignCommand>())).ReturnsAsync((new CancelCampaignResult(CancelCampaignResultEnum.Ok, null), new Dictionary<string, List<int>>()));
			}

            if (mockValidateValidValues)
            {
                _campaignValidationService.Setup(p => p.ValidateValidValues(It.IsAny<CampaignCreateCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>())).Returns(Task.CompletedTask);
            }

            return _campaignServiceBase;
        }


        // CampaignValidationService
        private Mock<CampaignValidationService> CreateDefaultCampaignValidationService(bool mockValidateMetadata = false)
        {
            Mock<IPartnerService> _partnerService = new Mock<IPartnerService>();
            Mock<IMediator> _mediatrMock = new Mock<IMediator>();

            var campaignCampaignValidationService = new Mock<CampaignValidationService>(_ownerRepository.Object
                                                                                        , _plasmaLogger.Object
                                                                                        , _countryDelegationRepository.Object
                                                                                        , null
                                                                                        , _partnerService.Object
                                                                                        , _masterDataService.Object
                                                                                        , _mediatrMock.Object)
            {
                CallBase = true
            };

            if (mockValidateMetadata)
            {
                campaignCampaignValidationService.Setup(p => p.ValidateData(It.IsAny<CampaignCreateCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(Task.FromResult(true));
            }
            else
            {
                campaignCampaignValidationService.Setup(p => p.ValidateMetaData(It.IsAny<MetadataCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(Task.FromResult(true));
            }

            var ownerObj = new OwnerSQL("ES", "ES", "ES", "ES", "ES");
            ownerObj.SetCountryDelegations(new List<CountryDelegationSQL>() { new CountryDelegationSQL() });
            _ownerRepository.Setup(p => p.GetOwnerByCountryCode(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>())).ReturnsAsync(ownerObj);

            string originTenant = "ES";
            string destinationTenant = "LDA";
            campaignCampaignValidationService.Setup(p => p.GetTenants(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync((originTenant, destinationTenant));
            campaignCampaignValidationService.Setup(p => p.GetTenantsForValidateValuesAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync((originTenant, destinationTenant));
            campaignCampaignValidationService.Setup(p => p.GetMasterData(It.IsAny<string>(), It.IsAny<string>()));//.Returns(new MappingDictionary());

            return campaignCampaignValidationService;
        }

        private Campaign FillCampaign()
        {
            return new Campaign()
            {
                I18NItems = new List<I18nItems>()
                {
                    new I18nItems()
                    {
                        Locale="ES"
                    }
                },
                CountrySource = "ES",
                CampaignId = "12345",
                Currency = "EUR",
                ActualStock = 1
            };
        }
        private List<CountryDelegationSecurityData> FillCountryDelegations()
        {
            return new List<CountryDelegationSecurityData>()
            {
                new CountryDelegationSecurityData()
                {
                    Id = 5,
                    MarketplaceType =  MarketplaceDelegationFactory.NewALDFLEXMarketplaceDelegation().MarketplaceTypeComputed,
                    Owner = new OwnerSQL("ES", "es-ES", "SPAIN", "ES", "ES")
                }
            };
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
    }
}
