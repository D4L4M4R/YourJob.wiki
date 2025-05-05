using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDbRepository.PartnersRepository;
using CosmosDbServices.Interfaces;
using Infrastructure;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Options;
using Omega.Business.Base.Enums;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace OmegaPartnerAPI.CosmosDbServices
{
	public class PartnerService : IPartnerService
	{
		/// <summary>
		/// IPlasmaLogger
		/// </summary>
		private readonly IPlasmaLogger _logService;
		/// <summary>
		/// Document db repository
		/// </summary>
		private readonly IPartnerCosmosRepository _partnerCosmosRepository;
		/// <summary>
		/// ServiceSettings
		/// </summary>
		private readonly ServiceSettings _serviceSettings;
		/// <summary>
		/// Cache
		/// </summary>
		private readonly IMemoryCache _cache;
		/// <summary>
		/// Partner cache
		/// </summary>
		private const string PARTNER_CACHE_KEY = "_PartnerByCodeCache_";

		/// <summary>
		/// Constructor
		/// </summary>
		/// <param name="serviceSettings"></param>
		/// <param name="cosmosSettings"></param>
		/// <param name="logService"></param>
		public PartnerService(IPartnerCosmosRepository partnerCosmosRepository,
								IOptions<ServiceSettings> serviceSettings,
								IPlasmaLogger logService, IMemoryCache cache)
		{
			_serviceSettings = serviceSettings.Value;
			_logService = logService;
			_partnerCosmosRepository = partnerCosmosRepository;
			_cache = cache;
		}

		/// <summary>
		/// Get List of partners
		/// </summary>
		/// <returns></returns>
		public async Task<List<PartnerDocument>> GetPartnerList()
		{
			try
			{
				return (await _partnerCosmosRepository.GetList())?.ToList();
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PartnerService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting partners", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}



		/// <summary>
		/// Creates a partner if not exist into cosmos db
		/// </summary>
		/// <param name="partner"></param>       
		/// <returns></returns>
		public async Task<PartnerDocument> CreatePartnerIfNotExist(PartnerDocument partner)
		{
			//The is is the same as the code
			partner.Id = partner.Code;
			//If tenant is empty, use the countrySource
			if (string.IsNullOrEmpty(partner.Tenant))
			{
				partner.Tenant = partner.CountrySource;
			}

			try
			{
				return await _partnerCosmosRepository.AddAsync(partner);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PartnerService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error adding partner", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}

		/// <summary>
		/// Delete partner in cosmos
		/// </summary>
		/// <param name="id"></param>        
		/// <param name="code></param>
		public async Task<bool> DeletePartner(string id, string code)
		{
			try
			{
				await _partnerCosmosRepository.DeleteAsync(id, code);

				// clear partner code cache
				ClearPartnerCodeCache(code);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PartnerService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error deleting partner", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			return true;
		}

		/// <summary>
		/// Update Partner in cosmos
		/// </summary>
		/// <param name="partner"></param>
		/// <returns></returns>
		public async Task<PartnerDocument> UpdatePartner(PartnerDocument partner)
		{
			if (string.IsNullOrWhiteSpace(partner.Code))
			{
				throw new ArgumentNullException(nameof(partner.Code));
			}

			PartnerDocument partnerUpdated = null;
			try
			{
				partnerUpdated = await _partnerCosmosRepository.UpdateAsync(partner);

				// clear partner code cache
				ClearPartnerCodeCache(partner.Code);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PartnerService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error updating partner", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			return partnerUpdated;
		}
		/// <summary>
		/// Get partner by code
		/// </summary>
		/// <returns></returns>
		public PartnerDocument GetPartnerByCode(string code)
		{
			if (string.IsNullOrEmpty(code))
			{
				throw new ArgumentException($"'{nameof(code)}' cannot be null or empty", nameof(code));
			}

			var list = new List<string> { code };
			var cacheKey = $"{PARTNER_CACHE_KEY}{code}";

			if (!_cache.TryGetValue(cacheKey, out PartnerDocument partner))
			{
				try
				{
					partner = GetPartnersByCodes(list).SingleOrDefault();
				}
				catch (Exception ex)
				{
					_logService.WriteLog("GetPartnerByCode", LogCodes.Error, errorDescription: "Unexpected error: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					throw;
				}
				// Sliding cache: it will expire cache if cache is not accessed within specified time
				var cacheEntryOptions = new MemoryCacheEntryOptions().SetSlidingExpiration(TimeSpan.FromMinutes(10));
				_cache.Set(cacheKey, partner, cacheEntryOptions);
			}
			return partner;
		}
		/// <summary>
		/// Get partners by code
		/// </summary>
		/// <param name="codes"></param>
		/// <returns></returns>
		public IEnumerable<PartnerDocument> GetPartnersByCodes(IEnumerable<string> codes)
		{
			List<PartnerDocument> partners;
			try
			{
				partners = _partnerCosmosRepository.GetPartnersByCodes(codes).ToList();
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PartnerService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting partner by codes {string.Join(",", codes)}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			return partners;
		}

		/// <summary>
		/// Clear partner code cache
		/// </summary>
		/// <param name="code"></param>
		protected void ClearPartnerCodeCache(string code)
		{
			if (string.IsNullOrEmpty(code))
			{
				throw new ArgumentException($"'{nameof(code)}' cannot be null or empty", nameof(code));
			}

			var cacheKey = $"{PARTNER_CACHE_KEY}{code}";
			try
			{
				_cache.Remove(cacheKey);
			}
			catch (Exception ex)
			{
				_logService.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error at Clear Partner Code {code} cache: {ex.Message}" + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
	}
}
