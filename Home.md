Tengo que cubrir esta clase con tests L1 para SonarQube:

using Ald.Omega.Dispatcher.Domain;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using Infrastructure;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace RepositorySQLServer.Repositories
{
    public class CarMarketplaceRepository : EfRepository<CarMarketplaceSQL>, ICarMarketplaceRepository
    {
        private readonly IPlasmaLogger _plasmaLogger;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="configuration"></param>
        /// <param name="plasmaLogger"></param>
        public CarMarketplaceRepository(IConfiguration configuration, IPlasmaLogger plasmaLogger) : base(configuration)
        {
            _plasmaLogger = plasmaLogger;
        }

        public CarMarketplaceSQL GetByIdWithDelegations(int carMarketplaceId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var carmarketplace =  _dbContext.CarMarketplaces.Include(p => p.MarketplaceDelegations).Single(p => p.Id == carMarketplaceId);
                return carmarketplace.Decrypt() as CarMarketplaceSQL;
            }
        }
        /// <summary>
        /// Add a marketplace delegation to the carmarketplace
        /// </summary>
        /// <param name="carMarketplaceId"></param>
        /// <param name="marketplaceDelegationData"></param>
        /// <returns></returns>
        /// <exception cref="InvalidOperationException">When the marketplace id already exists</exception>
        public async Task<MarketplaceDelegationSQL> AddMarketplaceDelegation(int carMarketplaceId, MarketplaceDelegationData marketplaceDelegationData)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var carMarketplace = _dbContext.CarMarketplaces.Include(p => p.MarketplaceDelegations).Single(p => p.Id == carMarketplaceId);
                carMarketplace.AddDelegation(marketplaceDelegationData.Name, marketplaceDelegationData.ApiUrl, marketplaceDelegationData.MarketplaceId, marketplaceDelegationData.RecomendedBrowseNodes, marketplaceDelegationData.LogoUrl, marketplaceDelegationData.CarMarketplaceFieldTypeRestrictions);
                await _dbContext.SaveChangesAsync();
                var result = carMarketplace.MarketplaceDelegations.Single(p => p.MarketplaceId == marketplaceDelegationData.MarketplaceId);
                result.Decrypt();
                return result;
            }
        }

        /// <summary>
        /// Delete a marketplace delegation to the carmarketplace
        /// </summary>
        /// <param name="carMarketplaceId"></param>
        /// <param name="marketplaceDelegationId"></param>
        /// <returns></returns>
        /// <exception cref="InvalidOperationException">When the marketplace id already exists</exception>
        public async Task DeleteMarketplaceDelegation(int carMarketplaceId, int marketplaceDelegationId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var carMarketplace = _dbContext.CarMarketplaces.Include(p=>p.MarketplaceDelegations).Single(p => p.Id == carMarketplaceId);
                var marketplaceDelegationSQL = carMarketplace.MarketplaceDelegations.Single(p => p.Id == marketplaceDelegationId);
                carMarketplace.DeleteDelegation(marketplaceDelegationSQL);
                await _dbContext.SaveChangesAsync();
            }
        }

        /// <summary>
        /// List of CarMarketplaces
        /// </summary>
        /// <returns></returns>
        public List<CarMarketplaceSQL> GetCarMarketplaces()
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                try
                {
                    var carMarketplaceSQLs = _dbContext.CarMarketplaces.ToList();
                    carMarketplaceSQLs.ForEach(p => p = (p.Decrypt() as CarMarketplaceSQL));
                    return carMarketplaceSQLs;
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Error Getting CarMarketplaces", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    throw;
                }
            }
        }
    }
}

Ya tengo esto preparado:

using Moq;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Helper;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CarMarketplaceRepositoryTest_L1
    {
        private readonly Mock<CarMarketplaceRepository> _carMarketplaceRepository;

        public CarMarketplaceRepositoryTest_L1()
        {
            var configuration = TestHelper.GetIConfigurationRoot();

            _carMarketplaceRepository = new Mock<CarMarketplaceRepository>(configuration)
            {
                CallBase = true
            };
        }


    }
}

Y tiene que seguir la misma línea igual que se hace en esta clase de tests, incluso en la nomenclatura de los tests:

using Ald.Omega.Dispatcher.Domain;
using FluentAssertions;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Moq;
using RepositorySQLServer;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Factory;
using RepositorySQLServerTest.Helper;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
	[ExcludeFromCodeCoverage]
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

		[Fact]
		public async Task DeleteCarsWithoutCampaignGroupWithContext_OneCarWithOneGroup_ShouldWork()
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
				var car = CarFactory.NewCar(2, 1, campaignParent);
				context.Owners.Add(owner); 
				context.CampaignParents.Add(campaignParent);				
				context.Car.Add(car);
				context.SaveChanges();
				context.CampaignGroup.Add(new CampaignGroupSQL(car, "1234GNN", true, false, "1234", "Category"));
				context.SaveChanges();

				//ACT
				var result = await _carRepository.Object.DeleteCarsWithoutCampaignGroupWithContext(context);


				//ASSERT
				result.Should().HaveCount(0);
			}
		}
	}
}
