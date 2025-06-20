using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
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
            var config = TestHelper.GetIConfigurationRoot(options);
            return new CountryOperationsRepository(config);
        }

        [Fact]
        public void GetCountryOperationsByDate_WithAndWithoutCountryCode_ShouldReturnExpectedResults()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;
            var now = DateTime.UtcNow;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                // Owners
                var ownerES = OwnerFactory.NewOwner(1); // ES
                var ownerFR = OwnerFactory.NewOwner(2);
                ownerFR.CountryCode = "FR";

                // Car marketplace y delegación
                var carMarketplace = CarMarketplaceFactory.NewCarMarketplaceWithoutDelegations(1);
                var marketplaceDelegation = new MarketplaceDelegationSQL("AMZ", "https://api", "MK1", "https://logo", "nodes")
                {
                    CarMarketplace = carMarketplace
                };

                // CountryDelegations
                var cdES = new CountryDelegationSQL(ownerES, marketplaceDelegation);
                var cdFR = new CountryDelegationSQL(ownerFR, marketplaceDelegation);

                // Requests con distintos dates y delegaciones
                var request1 = new RequestSQL(EntityTypeEnum.CampaignGroup, RequestTypeEnum.SubmitCampaign, "ENT-1", cdES, now.AddDays(-2));
                var request2 = new RequestSQL(EntityTypeEnum.CampaignGroup, RequestTypeEnum.SubmitCampaign, "ENT-2", cdES, now);
                var request3 = new RequestSQL(EntityTypeEnum.CampaignGroup, RequestTypeEnum.CancelCampaign, "ENT-3", cdFR, now.AddDays(-1));

                context.Owners.AddRange(ownerES, ownerFR);
                context.CarMarketplaces.Add(carMarketplace);
                context.MarketplaceDelegations.Add(marketplaceDelegation);
                context.CountryDelegations.AddRange(cdES, cdFR);
                context.Requests.AddRange(request1, request2, request3);

                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var repo = CreateRepository(options);

                //ACT
                var fullResult = repo.GetCountryOperationsByDate(now.AddDays(-5), now.AddDays(1));
                var esResult = repo.GetCountryOperationsByDate(now.AddDays(-5), now.AddDays(1), "ES");

                //ASSERT
                fullResult.Should().HaveCount(2);
                fullResult.SelectMany(x => x.Operations).Sum(x => x.OperationCount).Should().Be(3);

                var esCountry = fullResult.FirstOrDefault(c => c.CountryName == "ES");
                esCountry.Should().NotBeNull();
                esCountry!.Operations.Should().ContainSingle(o => o.Name == "Submit campaign" && o.OperationCount == 2);

                esResult.Should().HaveCount(1);
                esResult[0].CountryName.Should().Be("ES");
                esResult[0].Operations.Should().HaveCount(1);
                esResult[0].Operations[0].Name.Should().Be("Submit campaign");
                esResult[0].Operations[0].MarketplaceName.Should().Be("AMZ");
                esResult[0].Operations[0].OperationCount.Should().Be(2);
            }
        }
    }
}
