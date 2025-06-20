using Ald.Omega.Dispatcher.Domain;
using FluentAssertions;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Helper;
using System;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using Xunit;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L1")]
    [ExcludeFromCodeCoverage]
    public class ViewsRepositoryTest_L1
    {
        private ViewsRepository CreateRepository(DbContextOptions<SQLContext> options)
        {
            IConfiguration configuration = TestHelper.GetIConfigurationRoot(options);
            return new ViewsRepository(configuration);
        }

        [Fact]
        public void GetViewReportings_ShouldFilterByLocaleAndDate()
        {
            //ARRANGE
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;
            var now = DateTime.UtcNow;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                context.vw_reporting.AddRange(
                    new ViewReporting
                    {
                        Locale = "ES",
                        LastUpdateOmega = now.AddHours(-1),
                        CampaignName = "Campaña 1"
                    },
                    new ViewReporting
                    {
                        Locale = "FR",
                        LastUpdateOmega = now.AddHours(-3),
                        CampaignName = "Campagne 2"
                    },
                    new ViewReporting
                    {
                        Locale = "ES",
                        LastUpdateOmega = now.AddHours(-6),
                        CampaignName = "Campaña 3"
                    }
                );

                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var repo = CreateRepository(options);

                //ACT
                var resultES = repo.GetViewReportings("ES", now.AddHours(-2));
                var resultAll = repo.GetViewReportings("", now.AddHours(-4));

                //ASSERT
                resultES.Should().HaveCount(1);
                resultES[0].Locale.Should().Be("ES");
                resultES[0].CampaignName.Should().Be("Campaña 1");

                resultAll.Should().HaveCount(2);
                resultAll.Any(x => x.Locale == "ES").Should().BeTrue();
                resultAll.Any(x => x.Locale == "FR").Should().BeTrue();
            }
        }
    }
}
