Tengo que cubrir esta clase con tests L1 para SonarQube:

using Ald.Omega.Dispatcher.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Omega.Business;
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Threading.Tasks;

namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// Repository to access Country Table
    /// </summary>
    public class LogRepository : EfRepository<PlasmaLogSQL>, ILogRepository
    {        
        /// <summary>
        /// Constructor.
        /// </summary>
        /// <param name="configuration"></param>
        public LogRepository(IConfiguration configuration) : base(configuration)
        {
		}

        /// <summary>
        /// Clear current logs
        /// </summary>
        /// <returns></returns>
        public async Task<bool> ClearLog()
        {
            try
            {
                await DeleteAllAsync();
                return true;
            }
            catch
            {
                return false;
            }
        }

        /// <summary>
        /// Delete Old Logs
        /// </summary>
        /// <returns></returns>
        public async Task<bool> DeleteOldLogs()
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var data = await _dbContext.PlasmaLogs.Where(p => p.Date <= DateTime.Now.AddMonths(-2)).ToListAsync();
                if (data != null)
                {
                    _dbContext.PlasmaLogs.RemoveRange(data);
                    _dbContext.SaveChanges();
                }
            }

            return true;
        }
        /// <summary>
        /// Taking 50 and excluding some codes
        /// </summary>
        /// <returns></returns>
        public List<PlasmaLogSQL> GetLogs()
        {
            //Access Log , Warnings, Validation Error, Campaign Received
            int[] excludedCodes = { 900, 997, 723, 102, 101 };
            Debug.WriteLine("Get logs..." + DateTime.Now);
            using (var _dbContext = new SQLContext(connectionString))
            {
                var data = FilteredLogs(_dbContext).OrderByDescending(p => p.Date).Take(60).ToList();
                return data;
            }
        }
        public int GetMaxActivityLogId()
        {
			
			using (var _dbContext = new SQLContext(connectionString))
            {
                return FilteredLogs(_dbContext).Max(p => (int?)p.Id)??0;
            }
        }

		private IQueryable<PlasmaLogSQL> FilteredLogs(SQLContext _dbContext)
		{
			int[] excludedCodes = { 900, 997, 723, 102, 101 };
			return _dbContext.PlasmaLogs.Where(p => !excludedCodes.Contains(p.ActionType)).AsQueryable();
		}

		/// <summary>
		/// Get LogErrors by codes, environment
		/// </summary>
		/// <param name="ids"></param>
		/// <param name="environment"></param>
		/// <param name="selectedDateFrom"></param>
		/// <param name="selectedDateTo"></param>
		/// <param name="pageSize"></param>
		/// <param name="page"></param>
		/// <returns></returns>
		public Omega.Business.PagedResult<PlasmaLogSQL> GetErrors(List<int> ids, string environment = null, string selectedDateFrom = null, string selectedDateTo = null, int pageSize = 10, int page = 1)
        {            

            List<int> logsId = new List<int>();
            List<PlasmaLogSQL> data = null;

            using (var _dbContext = new SQLContext(connectionString))
            {
                var dataAux = _dbContext.PlasmaLogs
                                    .OrderByDescending(x => x.Date)
                                    .Where(x => ids.Contains(x.ActionType))
                                    .AsQueryable();

                if ((!String.IsNullOrEmpty(selectedDateFrom)) || (!String.IsNullOrEmpty(selectedDateTo)) || (!String.IsNullOrEmpty(environment)))
                {
                    DateTime? date1 = (selectedDateFrom != null && DateTime.TryParse(selectedDateFrom, out var dateFrom)) ? new DateTime(dateFrom.Year, dateFrom.Month, dateFrom.Day, 0, 0, 0) : (DateTime?)null;
                    DateTime? date2 = (selectedDateTo != null && DateTime.TryParse(selectedDateTo, out var dateTo)) ? new DateTime(dateTo.Year, dateTo.Month, dateTo.Day, 23, 59, 59) : (DateTime?)null;                                   

                    if (date1.HasValue)
                    {
                        dataAux = dataAux.Where(t =>
                           t.Date >= date1).AsQueryable();
                    }
                    if (date2.HasValue)
                    {
                        dataAux = dataAux.Where(t =>
                           t.Date <= date2).AsQueryable();
                    }
                    if(!string.IsNullOrWhiteSpace(environment))
                    {
                        dataAux = dataAux.Where(t => 
                            t.Environment == environment).AsQueryable();
                    }

                    logsId = dataAux.Select(p => p.Id).ToList();                    
                }

                if (logsId?.Count() > 0)
                {
                    data = dataAux.Where(p => logsId.Contains(p.Id)).ToList();
                }
                else
                {
                    data = dataAux.ToList();
                }

                Omega.Business.PagedResult<PlasmaLogSQL> result = new Omega.Business.PagedResult<PlasmaLogSQL>()
                {
                    CurrentPage = page,
                    PageSize = pageSize > 0 ? pageSize : 10,
                    RowCount = data.Count(),
                    Results = data.Skip(pageSize * (page - 1)).Take(pageSize).ToList()
                };
                return result;                
            }            
        }        

        /// <summary>
        /// Get Logs count
        /// </summary>
        /// <param name="ids"></param>
        /// <returns></returns>
        public int GetLogCount(List<int> ids)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var count = _dbContext.PlasmaLogs.Where(x => ids.Contains(x.ActionType)).Count();
                return count;
            }
        }

        /// <summary>
        /// Delete log by Id
        /// </summary>
        /// <param name="id"></param>
        /// <returns></returns>
        public async Task<bool> DeleteLogById(int id)
        {            
            using (var _dbContext = new SQLContext(connectionString))
            {                
                try
                {
                    //Get log
                    var logSQL = _dbContext.PlasmaLogs.Where(p => p.Id == id).FirstOrDefault();

                    if (logSQL != null)
                    {
                        _dbContext.PlasmaLogs.Remove(logSQL);
                        await _dbContext.SaveChangesAsync();
                        return true;
                    }
                    else
                    {
                        return false;
                    }
                }
                catch
                {
                    throw;
                }
            }
        }

        /// <summary>
        /// Get logs by action type (code)
        /// </summary>
        /// <param name="actionType"></param>
        /// <param name="campaignId"></param>
        /// <param name="environment"></param>
        /// <param name="selectedDateFrom"></param>
        /// <param name="selectedDateTo"></param>
        /// <param name="pageSize"></param>
        /// <param name="page"></param>
        /// <returns></returns>
        public PagedResult<PlasmaLogSQL> GetLogsByActionType(int actionType, string campaignId = null, string environment = null, string selectedDateFrom = null, string selectedDateTo = null, int pageSize = 10, int page = 1)
        {

            List<int> logsId = new List<int>();
            List<PlasmaLogSQL> data = null;

            using (var _dbContext = new SQLContext(connectionString))
            {
                var dataAux = _dbContext.PlasmaLogs
                                    .OrderByDescending(x => x.Date)
                                    .Where(x => x.ActionType == actionType)                                    
                                    .AsQueryable();

                if ((!String.IsNullOrEmpty(campaignId)) || (!String.IsNullOrEmpty(selectedDateFrom)) || (!String.IsNullOrEmpty(selectedDateTo)) || (!String.IsNullOrEmpty(environment)))
                {
                    DateTime? date1 = (selectedDateFrom != null && DateTime.TryParse(selectedDateFrom, out var dateFrom)) ? new DateTime(dateFrom.Year, dateFrom.Month, dateFrom.Day, 0, 0, 0) : (DateTime?)null;
                    DateTime? date2 = (selectedDateTo != null && DateTime.TryParse(selectedDateTo, out var dateTo)) ? new DateTime(dateTo.Year, dateTo.Month, dateTo.Day, 23, 59, 59) : (DateTime?)null;

                    if (date1.HasValue)
                    {
                        dataAux = dataAux.Where(t =>
                           t.Date >= date1).AsQueryable();
                    }
                    if (date2.HasValue)
                    {
                        dataAux = dataAux.Where(t =>
                           t.Date <= date2).AsQueryable();
                    }
                    if (!string.IsNullOrWhiteSpace(environment))
                    {
                        dataAux = dataAux.Where(t =>
                            t.Environment == environment).AsQueryable();
                    }
                    if (!string.IsNullOrWhiteSpace(campaignId))
                    {
                        dataAux = dataAux.Where(t =>
                        t.CampaignId == campaignId).AsQueryable();
                    }


                    logsId = dataAux.Select(p => p.Id).ToList();
                }

                if (logsId?.Count() > 0)
                {
                    data = dataAux.Where(p => logsId.Contains(p.Id)).ToList();
                }
                else
                {
                    data = dataAux.ToList();
                }

                PagedResult<PlasmaLogSQL> result = new PagedResult<PlasmaLogSQL>()
                {
                    CurrentPage = page,
                    PageSize = pageSize > 0 ? pageSize : 10,
                    RowCount = data.Count(),
                    Results = data.Skip(pageSize * (page - 1)).Take(pageSize).ToList()
                };
                return result;
            }
        }

        /// <summary>
        /// Create log
        /// </summary>
        /// <param name="logSQL"></param>
        /// <returns></returns>
        public async Task<bool> CreateLog(PlasmaLogSQL logSQL)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                _dbContext.PlasmaLogs.Add(logSQL);
                await _dbContext.SaveChangesAsync();
                return true;
            }
        }       
    }
}



Pero tiene que seguir la misma línea que esta clase de tests:

public class CarRepositoryUnitTest_L1
{
	private readonly Mock<CarRepository> _carRepository;

	public CarRepositoryUnitTest_L1()
	{
		var configuration = TestHelper.GetIConfigurationRoot();

		_carRepository = new Mock<CarRepository>(configuration)
		{
			CallBase = true
		};
	}


	[Fact]
	public async Task DeleteParentsWithoutCarsWithContext_WithOneCar_ShouldWork()
	{
		//ARRANGE
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());

		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			var owner = OwnerFactory.NewOwner(1);
			var campaignParent = ParentFactory.NewParent(1, owner);

			context.Owners.Add(owner);				
			context.CampaignParents.Add(campaignParent);				
			context.Car.Add(CarFactory.NewCar(1, 1, campaignParent));
			context.SaveChanges();

			//ACT
			var result = await _carRepository.Object.DeleteCarsWithoutCampaignGroupWithContext(context);

			//ASSERT
			result.Should().HaveCount(1);
		}
	}

	[Fact]
	public async Task DeleteCarsWithoutCampaignGroupWithContext_OneCarWithOneWhithout_ShouldWork()
	{
		//ARRANGE
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());

		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			var owner = OwnerFactory.NewOwner(1);
			var campaignParent = ParentFactory.NewParent(1, owner);
			var car1 = CarFactory.NewCar(1, 1, campaignParent);
			var car2 = CarFactory.NewCar(2, 1, campaignParent);

			context.Owners.Add(owner);				
			context.CampaignParents.Add(campaignParent);
			context.SaveChanges();
			context.Car.Add(car1);				
			context.Car.Add(car2);
			context.SaveChanges();
			context.CampaignGroup.Add(new CampaignGroupSQL(car2, "1234GNN", true, false, "1234", "Category"));

			context.SaveChanges();

			//ACT
			var result = await _carRepository.Object.DeleteCarsWithoutCampaignGroupWithContext(context);

			//ASSERT
			result.Should().HaveCount(1);
		}
	}
...
}


En principio los métodos que me han pedido cubrir son estos:

GetLogs
GetErrors
DeleteLogById
GetLogsByActionType
CreateLog

Si alguno es privado se cambiaría su ámbito para poder testearlo.


Ya tengo preparada la clase para los tests:

    public class LogRepositoryTest_L1
    {
		private readonly Mock<LogRepository> _logRepository;

        public LogRepositoryTest_L1()
        {
            var configuration = TestHelper.GetIConfigurationRoot();

            _logRepository = new Mock<LogRepository>(configuration)
            {
                CallBase = true
            };
        }
    }