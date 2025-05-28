Ahora tengo esta clase que necesito cubrir para SonarQube:

using Ald.MasterDataServices;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.CampaignService;
using Ald.Omega.Dispatcher.Domain.Enums;
using Infrastructure;
using Infrastructure.Exceptions;
using MasterDataCosmosDBService.Exceptions;
using MediatR;
using Microsoft.Extensions.Caching.Memory;
using Omega.Business.Base.Enums;
using Omega.Business.Enums;
using Omega.Business.Extensions;
using Omega.Business.Filters;
using Omega.Business.Validation;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.Application.Services
{
    public class CampaignValidationService : ICampaignValidationService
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
		/// _plasmaLogger
		/// </summary>
		protected readonly Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger _plasmaLogger;

        /// <summary>
        /// Cache
        /// </summary>
        private readonly IMemoryCache _cache;

        /// <summary>
        /// Tenants cache
        /// </summary>
        private const string TENANT_CACHE = "_TenantByCodeCache_";
        /// <summary>
        /// Tenants cache
        /// </summary>
        private const string TENANT_CACHE_OWNER = "_TenantByOwnerCodeCache_";
        /// <summary>
        /// Partner service
        /// </summary>
        private readonly IPartnerService _partnerService;
        private readonly IMasterDataService _masterDataService;

        /// <summary>
        /// Mediator
        /// </summary>
        private readonly IMediator _mediator;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="ownerRepository"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="masterDataService"></param>
        public CampaignValidationService(IOwnerRepository ownerRepository, PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger, ICountryDelegationRepository countryDelegationRepository,  IMemoryCache cache, IPartnerService partnerService, IMasterDataService masterDataService, IMediator mediator)
        {
            _ownerRepository = ownerRepository;
            _countryDelegationRepository = countryDelegationRepository;
            _plasmaLogger = plasmaLogger;
            _cache = cache;
            _partnerService = partnerService;
            _masterDataService = masterDataService;
            _mediator = mediator;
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
            secondaryErrors = new List<string>();
            primaryError = new List<string>();
            List<CountryDelegationSecurityData> countryDelegations = new List<CountryDelegationSecurityData>();
            var (countrySourcemod, marketplaceIdmod) = await GetTenantsForValidateValuesAsync(owner, countrySource, marketplaceId, string.Empty, string.Empty);
            try
            {
                var mainCountryDelegation = _countryDelegationRepository.GetCountryDelegationByMarketplaceId(marketplaceId, countrySourcemod, true);
                if (mainCountryDelegation == null)
                {
                    primaryError.Add($"MarketplaceId '{marketplaceId}' not valid for this country {countrySource}");
                }
                else
                {
                    countryDelegations.Add(mainCountryDelegation);
                }
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: $"Error validating marketplaceId: {marketplaceId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            if (secondaryMarketplaces?.Any() ?? false)
            {
                foreach (var secondaryMarketplaceId in secondaryMarketplaces)
                {
                    try
                    {
                        var secondaryCountryDelegation = _countryDelegationRepository.GetCountryDelegationByMarketplaceId(secondaryMarketplaceId, countrySourcemod, true);
                        if (secondaryCountryDelegation == null)
                        {
                            secondaryErrors.Add($"MarketplaceId '{secondaryMarketplaceId}' not valid for this country {countrySource}");
                        }
                        else
                        {
                            countryDelegations.Add(secondaryCountryDelegation);
                        }
                    }
                    catch (Exception ex)
                    {
                        _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: $"Error validating secondary marketplaceId {secondaryMarketplaceId}: {ex.Message}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                        throw;
                    }

                }
            }
            var errors = new CampaignMarketplaceValidationErrors(primaryError, secondaryErrors);
            return (countryDelegations, errors);
        }

        /// <summary>
        /// Validate campaign valid values
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="owner"></param>
        /// <param name="campaignIdLog"></param>
        /// <param name="receivedJson"></param>
        /// <param name="errorDescription"></param>
        public virtual async Task ValidateValidValues(CampaignCreateCommand campaignCreateCommand, string owner, string campaignIdLog, string receivedJson, Dictionary<string, List<string>> errorDescription)
        {
            string originTenant = string.Empty;
            string destinationTenant = string.Empty;

            //Create a list with all marketplaces where the campaign must be published
            var marketplaces = new List<string>() { campaignCreateCommand.MarketplaceId };
            if (campaignCreateCommand.SecondaryMarketplaces?.Any() ?? false)
            {
                foreach (var secondaryMarketplace in campaignCreateCommand.SecondaryMarketplaces)
                {
                    marketplaces.Add(secondaryMarketplace);
                }
            }

            //Check the valid values for each marketplace
            foreach (var marketplace in marketplaces)
            {
                //Get the tenants for the validation
                (originTenant, destinationTenant) = await GetTenants(owner, campaignCreateCommand.CountrySource, marketplace, campaignIdLog, receivedJson);
                
                await ValidateData(campaignCreateCommand, campaignIdLog, receivedJson, errorDescription, originTenant, destinationTenant, marketplace, owner);
            }
        }

        /// <summary>
        /// Validate Metadata valid values
        /// </summary>
        /// <param name="metadataCommand"></param>
        /// <param name="owner"></param>
        /// <param name="marketplace"></param>
        /// <param name="campaignIdLog"></param>
        /// <param name="receivedJson"></param>
        /// <param name="errorDescription"></param>
        /// <returns></returns>
        public virtual async Task ValidateMetadataValidValues(MetadataCommand metadataCommand, string owner, List<string> marketplaces, string campaignIdLog, string receivedJson, Dictionary<string, List<string>> errorDescription)
        {
            string originTenant = string.Empty;
            string destinationTenant = string.Empty;

            try 
            {
                //Check the valid values for each marketplace
                foreach (var marketplace in marketplaces)
                {
                    //Get the tenants for the validation                
                    (originTenant, destinationTenant) = await GetTenants(owner, metadataCommand.CountrySource, marketplace, campaignIdLog, receivedJson);

                    // Validate metadata valid values
                    await ValidateMetaData(metadataCommand, campaignIdLog, receivedJson, errorDescription, originTenant, destinationTenant, marketplace, owner);
                }
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: $"Error in validating metadata valid values", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        /// <summary>
        /// Get tenants
        /// </summary>
        /// <param name="owner"></param>
        /// <param name="countrySource"></param>
        /// <param name="marketplace"></param>
        /// <param name="campaignIdLog"></param>
        /// <param name="receivedJson"></param>        
        /// <returns></returns>
        protected internal virtual async Task<(string, string)> GetTenants(string owner, string countrySource, string marketplace,  string campaignIdLog, string receivedJson)
        {
            string originTenant;
            string destinationTenant;

            try
            {
                //Get the tenants for the validation
                (originTenant, destinationTenant) = await GetTenantsForValidateValuesAsync(owner, countrySource, marketplace, string.Empty, string.Empty);
                OwnerSQL ownerSql;
                var tenant_owner_cache_key = TENANT_CACHE_OWNER + owner;
                try
                {
                    if (!_cache.TryGetValue(tenant_owner_cache_key, out originTenant))
                    {
                        ownerSql = await _ownerRepository.GetOwnerByCountryCode(owner, false, false);
                        originTenant = string.IsNullOrWhiteSpace(ownerSql?.Tenant) ? owner : ownerSql?.Tenant;
                        if (!string.IsNullOrEmpty(originTenant))
                        {
                            var cacheEntryOptions = new MemoryCacheEntryOptions().SetAbsoluteExpiration(TimeSpan.FromMinutes(10));
                            _cache.Set(tenant_owner_cache_key, originTenant, cacheEntryOptions);
                        }                        
                    }
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: $"Error getting owner by {originTenant}", exceptionMessage: ex.Message);
                    throw;
                }               
                
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: $"Error in GetTenants: {marketplace}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return (originTenant, destinationTenant);
        }

        /// <summary>
        /// Connect to validate the data from a tenant to other
        /// </summary>
        /// <param name="campaignCreateCommand"></param>
        /// <param name="campaignIdLog"></param>
        /// <param name="receivedJson"></param>
        /// <param name="errorDescription"></param>
        /// <param name="originTenant"></param>
        /// <param name="destinationTenant"></param>
        /// <param name="marketplace"></param>
        /// <param name="owner"></param>        
        protected internal virtual async Task ValidateData(CampaignCreateCommand campaignCreateCommand, string campaignIdLog, string receivedJson, Dictionary<string, List<string>> errorDescription, string originTenant, string destinationTenant, string marketplace, string owner)
        {
            // Validate campaign correct data
            try
            {                
                var data = GetMasterData(originTenant, destinationTenant);
                ValidateValue validateValue = new ValidateValue(data);

                var validationCommand = new CampaignCreateValidationCommand(campaignCreateCommand, validateValue);

                var result = await _mediator.Send(validationCommand);

                if (result.Count > 0)
                {
                    _plasmaLogger.WriteLog(campaignIdLog, LogCodes.CampaignValidation, receivedjson: "", errorDescription: Helpers.ConvertListToString(result));
                    foreach (var keyvalue in result)
                    {
                        foreach (var value in keyvalue.Value)
                        {
                            errorDescription.AddItem(keyvalue.Key, $"{marketplace} - {value}");
                        }
                    }
                }
            }
            catch (NullMasterDataException ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: ex.Message, exceptionMessage: ex.Message);
                throw;
            }
            catch (TenantNotConfiguratedException ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: ex.Message, exceptionMessage: ex.Message);
                throw;
            }
        }

        /// <summary>
        /// Validate metaData
        /// </summary>
        /// <param name="metadataCommand"></param>
        /// <param name="campaignIdLog"></param>
        /// <param name="receivedJson"></param>
        /// <param name="errorDescription"></param>
        /// <param name="originTenant"></param>
        /// <param name="destinationTenant"></param>
        /// <param name="marketplace"></param>
        /// <param name="owner"></param>
        /// <returns></returns>
        protected internal virtual async Task ValidateMetaData(MetadataCommand metadataCommand , string campaignIdLog, string receivedJson, Dictionary<string, List<string>> errorDescription, string originTenant, string destinationTenant, string marketplace, string owner)
        {
            // Validate campaign correct data
            try
            {
                var data = GetMasterData(originTenant, destinationTenant);
                ValidateValue validateValue = new ValidateValue(data);

                var validationCommand = new MetadataValidationCommand(metadataCommand, validateValue);

                var result = await _mediator.Send(validationCommand);

                if (result.Count > 0)
                {
                    _plasmaLogger.WriteLog(campaignIdLog, LogCodes.CampaignValidation, receivedjson: "", errorDescription: Helpers.ConvertListToString(result));
                    foreach (var keyvalue in result)
                    {
                        foreach (var value in keyvalue.Value)
                        {
                            errorDescription.AddItem(keyvalue.Key, $"{marketplace} - {value}");
                        }
                    }
                }
            }
            catch (NullMasterDataException ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: ex.Message, exceptionMessage: ex.Message);
                throw;
            }
            catch (TenantNotConfiguratedException ex)
            {
                _plasmaLogger.WriteLog(campaignIdLog, LogCodes.Error, receivedjson: receivedJson, errorDescription: ex.Message, exceptionMessage: ex.Message);
                throw;
            }
        }

        /// <summary>
        /// Get tenants from partner api
        /// </summary>
        /// <param name="owner"></param>
        /// <param name="countrySource"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="originTenant"></param>
        /// <param name="destinationTenant"></param>
        protected internal virtual async Task<(string,string)> GetTenantsForValidateValuesAsync(string owner, string countrySource, string marketplaceId, string originTenant, string destinationTenant)
        {
            originTenant = owner;
            if (marketplaceId == "Mock")
            {
                destinationTenant = $"{marketplaceId}_{countrySource}";
            }
            else
            {
                if (MarketplaceEnum.IsAmazonMarketplace(marketplaceId))
                {
                    destinationTenant = marketplaceId;
                }
                else
                {
                    var tenant_cache_key = TENANT_CACHE + marketplaceId;
                    try
                    {
                        if (!_cache.TryGetValue(tenant_cache_key, out destinationTenant))
                        {
                            destinationTenant = await _partnerService.GetPartnerTenant(marketplaceId);

                            if (!string.IsNullOrEmpty(destinationTenant))
                            {
                                var cacheEntryOptions = new MemoryCacheEntryOptions().SetAbsoluteExpiration(TimeSpan.FromMinutes(10));
                                _cache.Set(tenant_cache_key, destinationTenant, cacheEntryOptions);
                            }
                        }
                    }
                    catch (Exception ex)
                    {
                        _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: $"Error getting tenants from partner with marketplaceId: {marketplaceId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                        throw;
                    }
                }
            }
            return (originTenant, destinationTenant);
        }

        protected internal virtual MappingDictionary GetMasterData(string originTenant, string destinationTenant)
        {
            if (string.IsNullOrWhiteSpace(originTenant))
            {
                throw new ArgumentException("Wrong data parameter", nameof(originTenant));
            }
            try
            {
                return _masterDataService.ValidationBetweenTenants(originTenant, destinationTenant);
            }
            catch (TenantNotConfiguratedException ex)
            {
                _plasmaLogger.WriteLog("", LogCodes.Error, receivedjson: "", errorDescription: ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog("", LogCodes.Error, receivedjson: "", errorDescription: ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }
        
    }
}

Ya he creado esto:

using Ald.MasterDataServices;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using MediatR;
using Microsoft.Extensions.Caching.Memory;
using Moq;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignValidationServiceTest_L0
    {
        private readonly Mock<IOwnerRepository> ownerRepository;
        private readonly Mock<IPlasmaLogger> plasmaLogger;
        private readonly Mock<ICountryDelegationRepository> countryDelegationRepository;
        private readonly Mock<IMemoryCache> cache;
        private readonly Mock<IPartnerService> partnerService;
        private readonly Mock<IMasterDataService> masterDataService;
        private readonly Mock<IMediator> mediator;

        public CampaignValidationServiceTest_L0()
        {
            ownerRepository = new Mock<IOwnerRepository>();
            plasmaLogger = new Mock<IPlasmaLogger>();
            countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            cache = new Mock<IMemoryCache>();
            partnerService = new Mock<IPartnerService>();
            masterDataService = new Mock<IMasterDataService>();
            mediator = new Mock<IMediator>();
        }
    }
}
