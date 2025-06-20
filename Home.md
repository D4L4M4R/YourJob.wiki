Ahora necesito lo mismo para esta clase:

using Ald.Omega.Dispatcher.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// Views repository
    /// </summary>
    public class ViewsRepository : IViewsRepository
	{
		/// <summary>
		/// Dataase connection string
		/// </summary>
		protected string connectionString = string.Empty;
		IConfiguration _configuration = null;
		/// <summary>
		/// Constructor
		/// </summary>
		/// <param name="configuration"></param>
		public ViewsRepository(IConfiguration configuration) 
		{
			_configuration = configuration;
			connectionString = _configuration.GetConnectionString("DefaultConnection");
		}
		/// <summary>
		/// Get view reportings
		/// </summary>
		/// <param name="country"></param>
		/// <param name="lastUpdate"></param>
		/// <returns></returns>
		public List<ViewReporting> GetViewReportings(string country, DateTime lastUpdate)
		{
			using (var _dbContext = new SQLContext(connectionString))
			{
				List<ViewReporting> results;

				if (country != string.Empty)
				{
					results = _dbContext.vw_reporting.Where(x => x.Locale == country && x.LastUpdateOmega >= lastUpdate).ToList();
				}
				else
				{
					results = _dbContext.vw_reporting.Where(x => x.LastUpdateOmega >= lastUpdate).ToList();
				}

				return results;
			}
		}

		public async Task<List<EvolutionSQL>> GetEntityEvolution(int id, int entityType)
		{
			using (var _dbContext = new SQLContext(connectionString))
			{
				try
				{
					return await _dbContext.EntitiesEvolutions.Include(p=>p.EntityType).Where(t => t.EntityId == id && t.EntityType.Code == entityType).OrderByDescending(p => p.Id).ToListAsync();
				}
				catch
				{
					return null;
				}
			}
		}
		/// <summary>
		/// GetViewEntitiesEvolutionExtended
		/// </summary>
		/// <param name="country"></param>
		/// <param name="lastUpdate"></param>
		/// <returns></returns>
		public List<EvolutionExtendedSQL> GetViewEntitiesEvolutionExtended(string country, DateTime lastUpdate)
		{
			using (var _dbContext = new SQLContext(connectionString))
			{
				List<EvolutionExtendedSQL> results;

				if (country != string.Empty)
				{
					results = _dbContext.EntitiesEvolutionExtended.Where(x => x.Locale == country && x.LastUpdateOmega >= lastUpdate).ToList();
				}
				else
				{
					results = _dbContext.EntitiesEvolutionExtended.Where(x => x.LastUpdateOmega >= lastUpdate).ToList();
				}

				return results;
			}
        }

		/// <summary>
		/// GetViewAmzMkSettlementsReport
		/// </summary>
		/// <param name="countryDelegationId"></param>
		/// <param name="fromDate"></param>
		/// <param name="toDate"></param>
		/// <returns></returns>
		public async Task<List<AmzMKSettlementsReportViewModel>> GetViewAmzMkSettlementsReport(int countryDelegationId, DateTime fromDate, DateTime toDate)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                List<AmzMKSettlementsReportViewModel> results;

                results = await _dbContext.AmzMKSettlemetsReportView.Where(x => x.CountryDelegationId == countryDelegationId && x.PostedDate >= fromDate && x.PostedDate <= toDate).Select(x => new AmzMKSettlementsReportViewModel() {
				CountryDelegationId = x.CountryDelegationId,
				DepositDate = x.DepositDate,
				ItemRelatedFeeAmount = x.ItemRelatedFeeAmount,
				ItemRelatedFeeType = x.ItemRelatedFeeType,
				OrderId = x.OrderId,
				OtherAmount = x.OtherAmount,
				PostedDate = x.PostedDate,
				PriceAmount = x.PriceAmount,
				PriceType = x.PriceType,
				QuantityPurchased = x.QuantityPurchased,
				SettlementEndDate = x.SettlementEndDate,
				SettlementId = x.SettlementId,
				SettlementStartDate = x.SettlementStartDate,
				TotalAmount = x.TotalAmount,
				TransactionType	= x.TransactionType
				}).ToListAsync();

                return results;
            }
		}

		/// <summary>
		/// GetViewAmzPaySettlementsReport
		/// </summary>
		/// <param name="countryDelegationId"></param>
		/// <param name="fromDate"></param>
		/// <param name="toDate"></param>
		/// <returns></returns>
		public async Task<List<AmzPaySettlementsReportViewModel>> GetViewAmzPaySettlementsReport(int countryDelegationId, DateTime fromDate, DateTime toDate)
		{
			using (var _dbContext = new SQLContext(connectionString))
			{
				List<AmzPaySettlementsReportViewModel> results;

				results = await _dbContext.AmzPaySettlemetsReportView.Where(x => x.CountryDelegationId == countryDelegationId 
					&& x.TransactionPostedDate != null 
					&& DateTime.Parse(x.TransactionPostedDate) >= fromDate 
					&& DateTime.Parse(x.TransactionPostedDate) <= toDate).
					Select(x => new AmzPaySettlementsReportViewModel() { 
					CountryDelegationId = x.CountryDelegationId,
					SettlementId = x.SettlementId,
					SettlementStartDate = x.SettlementStartDate,
					SettlementEndDate = x.SettlementEndDate,
					TransactionType = x.TransactionType					
					})
					.ToListAsync();

				return results;
			}
		}
	}
}
