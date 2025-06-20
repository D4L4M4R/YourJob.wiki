using Ald.Omega.Dispatcher.Domain;
using FluentAssertions;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Moq;
using Omega.Business.Base.Enums;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Factory;
using RepositorySQLServerTest.Helper;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L1")]
    [ExcludeFromCodeCoverage]
    public class CarMarketplaceRepositoryUnitTest_L1
    {
        private readonly Mock<IPlasmaLogger> _logger;

        public CarMarketplaceRepositoryUnitTest_L1()
        {
            _logger = new Mock<IPlasmaLogger>();
        }

        private CarMarketplaceRepository CreateRepository(DbContextOptions<SQLContext> options)
        {
            var configuration = TestHelper.GetIConfigurationRoot(options);
            return new CarMarketplaceRepository(configuration, _logger.Object);
        }

        [Fact]
        public async Task AddMarketplaceDelegation_ShouldAddDelegation()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                var carMarketplace = CarMarketplaceFactory.NewCarMarketplace(1);
                context.CarMarketplaces.Add(carMarketplace);
                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var repository = CreateRepository(options);

                var delegationData = new MarketplaceDelegationData
                {
                    Name = "TestDelegation",
                    ApiUrl = "https://api.test.com",
                    MarketplaceId = "TEST123",
                    RecomendedBrowseNodes = "node1,node2",
                    LogoUrl = "https://logo.test.com",
                    CarMarketplaceFieldTypeRestrictions = new List<CarMarketplaceFieldTypeRestrictionSQL>()
                };

                //ACT
                var result = await repository.AddMarketplaceDelegation(1, delegationData);

                //ASSERT
                result.Should().NotBeNull();
                result.MarketplaceId.Should().Be("TEST123");
            }
        }

        [Fact]
        public async Task DeleteMarketplaceDelegation_ShouldDeleteDelegation()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

            int delegationId;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                var carMarketplace = CarMarketplaceFactory.NewCarMarketplace(1);
                carMarketplace.AddDelegation("Test", "https://api", "MARKET123", "nodes", "logo", new List<CarMarketplaceFieldTypeRestrictionSQL>());
                context.CarMarketplaces.Add(carMarketplace);
                context.SaveChanges();

                delegationId = carMarketplace.MarketplaceDelegations.First().Id;
            }

            using (var context = new SQLContext(options))
            {
                var repository = CreateRepository(options);

                //ACT
                await repository.DeleteMarketplaceDelegation(1, delegationId);
            }

            using (var context = new SQLContext(options))
            {
                var carMarketplace = context.CarMarketplaces.Include(c => c.MarketplaceDelegations).Single(c => c.Id == 1);
                carMarketplace.MarketplaceDelegations.Should().BeEmpty();
            }
        }

        [Fact]
        public void GetCarMarketplaces_ShouldReturnDecryptedItems()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                context.CarMarketplaces.Add(CarMarketplaceFactory.NewCarMarketplace(1));
                context.CarMarketplaces.Add(CarMarketplaceFactory.NewCarMarketplace(2));
                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var repository = CreateRepository(options);

                //ACT
                var result = repository.GetCarMarketplaces();

                //ASSERT
                result.Should().HaveCount(2);
                result.All(c => c is CarMarketplaceSQL).Should().BeTrue();
            }
        }

        [Fact]
        public void GetByIdWithDelegations_ShouldReturnWithDelegations()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                var carMarketplace = CarMarketplaceFactory.NewCarMarketplace(1);
                carMarketplace.AddDelegation("Test", "https://api", "MARKET123", "nodes", "logo", new List<CarMarketplaceFieldTypeRestrictionSQL>());

                context.CarMarketplaces.Add(carMarketplace);
                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var repository = CreateRepository(options);

                //ACT
                var result = repository.GetByIdWithDelegations(1);

                //ASSERT
                result.Should().NotBeNull();
                result.MarketplaceDelegations.Should().HaveCount(1);
            }
        }
    }
}
