Así ha quedado el test:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using DocumentFormat.OpenXml.Office2010.Ink;
using FluentAssertions;
using Infrastructure;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Moq;
using RepositorySQLServer;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Factory;
using RepositorySQLServerTest.Helper;
using System;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using Xunit;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CountryOperationsRepositoryTest_L1
    {
        private readonly Mock<CountryOperationsRepository> _countryOperationsRepository;

        public CountryOperationsRepositoryTest_L1()
        {
            var configuration = TestHelper.GetIConfigurationRoot();

            _countryOperationsRepository = new Mock<CountryOperationsRepository>(configuration)
            {
                CallBase = true
            };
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
                var ownerES = OwnerFactory.NewOwner(1);
                var ownerFR = OwnerFactory.NewOwner(2);
                ownerFR.CountryCode = "FR";

                // Car marketplace and delegation
                var carMarketplace = new CarMarketplaceSQL("Test Marketplace 1", MarketplaceTypeEnum.Mock.Code);
                var marketplaceDelegation = new MarketplaceDelegationSQL("AMZ", "https://api", "MK1", "https://logo", "nodes")
                {
                    CarMarketplace = carMarketplace
                };

                // CountryDelegations
                var cdES = new CountryDelegationSQL(ownerES, marketplaceDelegation);
                var cdFR = new CountryDelegationSQL(ownerFR, marketplaceDelegation);

                // Requests with different dates and delegations
                var request1 = new RequestSQL(EntityTypeEnum.CampaignGroup, RequestTypeEnum.SubmitCampaign, "ENT-1", cdES, now.AddDays(-2));
                var request2 = new RequestSQL(EntityTypeEnum.CampaignGroup, RequestTypeEnum.SubmitCampaign, "ENT-2", cdES, now);
                var request3 = new RequestSQL(EntityTypeEnum.CampaignGroup, RequestTypeEnum.CancelCampaign, "ENT-3", cdFR, now.AddDays(-1));

                context.Owners.AddRange(ownerES, ownerFR);
                context.CarMarketplaces.Add(carMarketplace);
                context.MarketplaceDelegations.Add(marketplaceDelegation);
                context.CountryDelegations.AddRange(cdES, cdFR);
                context.Requests.AddRange(request1, request2, request3);

                context.SaveChanges();

                //ACT
                var fullResult = _countryOperationsRepository.Object.GetCountryOperationsByDateWithContext(context, now.AddDays(-5), now.AddDays(1));
                var esResult = _countryOperationsRepository.Object.GetCountryOperationsByDateWithContext(context, now.AddDays(-5), now.AddDays(1), "ES");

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


Pero obtengo este error:

Message: 
  Expected esCountry!.Operations to contain a single item matching (o.Name == "Submit campaign") AndAlso (o.OperationCount == Convert(2, Nullable`1)), but no such item was found.

Stack Trace: 
  LateBoundTestFramework.Throw(String message)
  TestFrameworkProvider.Throw(String message)
  DefaultAssertionStrategy.HandleFailure(String message)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(String message, Object[] args)
  GenericCollectionAssertions`3.ContainSingle(Expression`1 predicate, String because, Object[] becauseArgs)
  CountryOperationsRepositoryTest_L1.GetCountryOperationsByDate_WithAndWithoutCountryCode_ShouldReturnExpectedResults() line 88
  RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
  MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)
