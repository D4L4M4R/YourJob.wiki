using Ald.Omega.Dispatcher.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System;
using System.Collections.Generic;
using System.Linq;

namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// CountryOperationsRepository
    /// </summary>
    public class CountryOperationsRepository: EfRepository<RequestSQL>, ICountryOperationsRepository
	{
		/// <summary>
		/// Constructor
		/// </summary>
		/// <param name="configuration"></param>
		public CountryOperationsRepository(IConfiguration configuration) : base(configuration)
		{
		}
		/// <summary>
		/// Get Country Operations By Date
		/// </summary>
		/// <param name="dateFrom"></param>
		/// <param name="dateTo"></param>
		/// <param name="countryCode">Optional</param>
		/// <returns></returns>
		public List<CountryOperationsDTO> GetCountryOperationsByDate(DateTime dateFrom, DateTime dateTo, string countryCode="")
        {		
			using (var _dbContext = new SQLContext(connectionString))
			{
				var dataAux = _dbContext.Requests.Include(p => p.RequestType).Include(p => p.CountryDelegation.MarketplaceDelegation.CarMarketplace)
							  .Where(d=> d.Date >= dateFrom && d.Date <= dateTo).AsQueryable();
				if(!string.IsNullOrEmpty(countryCode))
			    {
					dataAux = dataAux.Where(p => p.CountryDelegation.Owner.CountryCode == countryCode);
				}
				var data =  (from d in dataAux
							group d by new
							{
								d.CountryDelegation.MarketplaceDelegation.Name,
								d.RequestType.Description,
								d.CountryDelegation.Owner.CountryCode
							} into g
							select new
							{
								CountryName = g.Key.CountryCode,
								RequestType = g.Key.Description,
								MarketplaceName = g.Key.Name,
								Count = g.Count()
							}).ToList();


				return data.GroupBy(g => g.CountryName)
					.Select(p => new CountryOperationsDTO()
					{
						CountryName = p.Key,
						Operations = p.ToList().Select(p => new CountryOperationDTO()
						{
							MarketplaceName = p.MarketplaceName,
							Name = p.RequestType,
							OperationCount = p.Count
						}).ToList()
					}).OrderBy(p=>p.CountryName).ToList();
			}
		}

	}
}
