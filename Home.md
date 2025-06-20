using Ald.Omega.Dispatcher.Domain;
using FluentAssertions;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Factory;
using RepositorySQLServerTest.Helper;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using Xunit;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L1")]
    [ExcludeFromCodeCoverage]
    public class CountryOperationsRepositoryUnitTest_L1
    {
        private CountryOperationsRepository CreateRepository(DbContextOptions<SQLContext> options)
        {
            var configuration = TestHelper.GetIConfigurationRoot(options);
            return new CountryOperationsRepository(configuration);
        }

        [Fact]
        public void GetCountryOperationsByDate_WithAndWithoutCountryCode_ShouldWork()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;
            var now = DateTime.UtcNow;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                var ownerES = OwnerFactory.NewOwner(1);
                var ownerFR = OwnerFactory.NewOwner(2);
                ownerFR.CountryCode = "FR";

                var requestType = new RequestTypeSQL("Type A", "type-a");
                var carMarketplace = CarMarketplaceFactory.NewCarMarketplaceWithoutDelegations(1);
                var marketplaceDelegation = new MarketplaceDelegationSQL("Delegation A", "https://api", "MK123", "https://logo", "nodes")
                {
                    CarMarketplace = carMarketplace
                };
                var countryDelegationES = new CountryDelegationSQL(ownerES, marketplaceDelegation);
                var countryDelegationFR = new CountryDelegationSQL(ownerFR, marketplaceDelegation);

                var request1 = new RequestSQL("code1", requestType, countryDelegationES, now.AddDays(-1));
                var request2 = new RequestSQL("code2", requestType, countryDelegationES, now);
                var request3 = new RequestSQL("code3", requestType, countryDelegationFR, now.AddDays(-2));

                context.Owners.AddRange(ownerES, ownerFR);
                context.RequestTypes.Add(requestType);
                context.CarMarketplaces.Add(carMarketplace);
                context.MarketplaceDelegations.Add(marketplaceDelegation);
                context.CountryDelegations.AddRange(countryDelegationES, countryDelegationFR);
                context.Requests.AddRange(request1, request2, request3);
                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var repo = CreateRepository(options);

                //ACT
                var allResults = repo.GetCountryOperationsByDate(now.AddDays(-10), now.AddDays(1));
                var onlyES = repo.GetCountryOperationsByDate(now.AddDays(-10), now.AddDays(1), "ES");

                //ASSERT
                allResults.Should().HaveCount(2);
                allResults.SelectMany(r => r.Operations).Sum(o => o.OperationCount).Should().Be(3);

                onlyES.Should().HaveCount(1);
                onlyES.First().CountryName.Should().Be("ES");
                onlyES.First().Operations.Should().HaveCount(1);
                onlyES.First().Operations.First().OperationCount.Should().Be(2);
            }
        }
    }
}
