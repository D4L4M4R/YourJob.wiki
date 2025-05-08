using Ald.Omega.Dispatcher.Domain.Enums;
using Microsoft.Extensions.Configuration;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using RepositorySQLServer;
using RepositorySQLServer.Repositories;
using System.Collections.Generic;
using System.Linq;
using static Infrastructure.InfrastructureConstants;
using FluentAssertions;
using Xunit;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.Domain;
using Microsoft.Extensions.Caching.Memory;
using Moq;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class MarketplaceDelegationRepositoryUnitTest_L1
    {
        private IConfiguration MokConfiguration { get; set; }
        private Mock<IMemoryCache> memoryCache { get; set; }
        MarketplaceDelegationRepository marketplaceDelegationRepository {  get; set; }

        public MarketplaceDelegationRepositoryUnitTest_L1()
        {
            MokConfiguration = new ConfigurationBuilder().Build();
            memoryCache = new Mock<IMemoryCache>();
            marketplaceDelegationRepository = new MarketplaceDelegationRepository(MokConfiguration, memoryCache.Object);
        }

        [Fact]
        public void AddRestrictions_ToMarketplaceDelegation_ShouldReturnSameRestrictionsByQuery()
        {
            //Arrange
            int carMarketplaceId = 55;
            int marketplaceDelegationId = 1;
            int countryDelegation = 1;
            int campaignId = 123;

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, 1, CampaignStatus.Created.Description, CampaignMarketplaceStatus.Published.Description, campaignId: campaignId, countryDelegationId: countryDelegation, ownerId: 5, campaignGroupId: 99, campaignParentId: 105, marketplaceDelegationId: marketplaceDelegationId, carmarketplaceId: carMarketplaceId);

          
            context.MarketplaceDelegations.Should().HaveCountGreaterThan(0, "It should have MarketplaceDelegations");

            var marketplace = context.MarketplaceDelegations.ToList().FirstOrDefault();

			var restrictions = new List<Ald.Omega.Dispatcher.Domain.CarMarketplaceFieldTypeRestrictionData>
			{
				new(FieldTypeRestrictionEnum.MaximumCompatibleNumberSeats, true),
				new(FieldTypeRestrictionEnum.NumberOfDoors, true),
			};


			marketplace.SetCarMarketplaceFieldTypeRestrictions(restrictions);

            context.SaveChanges();

            var marketplaceDelegation = marketplaceDelegationRepository.GetMarketplaceDelegationByIdQuery_WithContext(carMarketplaceId, marketplaceDelegationId, context);

            marketplaceDelegation.Restrictions.Should().NotBeNull();
            marketplaceDelegation.Restrictions.Should().HaveCount(restrictions.Count);
        }

        [Fact]
        public async Task AddRestrictions_ToMarketplaceDelegation_ShouldReturnSameRestrictionsById()
        {
            //Arrange
            int carMarketplaceId = 55;
            int marketplaceDelegationId = 1;
            int countryDelegation = 1;
            int campaignId = 123;

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, 1, CampaignStatus.Created.Description, CampaignMarketplaceStatus.Published.Description, campaignId: campaignId, countryDelegationId: countryDelegation, ownerId: 5, campaignGroupId: 99, campaignParentId: 105, marketplaceDelegationId: marketplaceDelegationId, carmarketplaceId: carMarketplaceId);

            var restrictions = new List<Ald.Omega.Dispatcher.Domain.CarMarketplaceFieldTypeRestrictionData>
            {
                new(FieldTypeRestrictionEnum.MaximumCompatibleNumberSeats, true),
                new(FieldTypeRestrictionEnum.NumberOfDoors, true),
            };

            context.MarketplaceDelegations.Should().HaveCountGreaterThan(0, "It should have MarketplaceDelegations");

            var marketplace = context.MarketplaceDelegations.ToList().FirstOrDefault();

            marketplace.SetCarMarketplaceFieldTypeRestrictions(restrictions);

            context.SaveChanges();

            var marketplaceDelegation = await marketplaceDelegationRepository.GetMarketplaceDelegationById_WithContext(carMarketplaceId, marketplaceDelegationId, context);

            marketplaceDelegation.CarMarketplaceFieldTypeRestrictions.Should().NotBeNull();
            marketplaceDelegation.CarMarketplaceFieldTypeRestrictions.Should().HaveCount(restrictions.Count);
        }

		[Fact]
		public async Task WithRestrictions_ModifyThem_ShouldHaveTheNewOnes()
		{
			//Arrange
			int carMarketplaceId = 55;
			int marketplaceDelegationId = 1;
			int countryDelegation = 1;
			int campaignId = 123;

			using var context = new SQLContext(CreateOptions());
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			(new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, 1, CampaignStatus.Created.Description, CampaignMarketplaceStatus.Published.Description, campaignId: campaignId, countryDelegationId: countryDelegation, ownerId: 5, campaignGroupId: 99, campaignParentId: 105, marketplaceDelegationId: marketplaceDelegationId, carmarketplaceId: carMarketplaceId);


			context.MarketplaceDelegations.Should().HaveCountGreaterThan(0, "It should have MarketplaceDelegations");

			var marketplace = context.MarketplaceDelegations.ToList().FirstOrDefault();

			var restrictions = new List<CarMarketplaceFieldTypeRestrictionData>
			{
				new(FieldTypeRestrictionEnum.MaximumCompatibleNumberSeats, false),
				new(FieldTypeRestrictionEnum.NumberOfDoors, false),
			};
            await marketplaceDelegationRepository.UpdateMarketplaceDelegation_WithContext(carMarketplaceId, marketplaceDelegationId, new MarketplaceDelegationData(marketplace.Name, marketplace.ApiUrl, marketplace.MarketplaceId, marketplace.LogoUrl, marketplace.RecomendedBrowseNodes, restrictions), context);
			
			//act
			context.SaveChanges();

			var marketplaceDelegation = marketplaceDelegationRepository.GetMarketplaceDelegationByIdQuery_WithContext(carMarketplaceId, marketplaceDelegationId, context);
			//assert
			marketplaceDelegation.Restrictions.Should().NotBeNull();
			marketplaceDelegation.Restrictions.Should().HaveCount(restrictions.Count);

            //arrange
			marketplace = context.MarketplaceDelegations.ToList().FirstOrDefault();
			restrictions = new List<CarMarketplaceFieldTypeRestrictionData>
			{
				new(FieldTypeRestrictionEnum.MaximumCompatibleNumberSeats, true),
				new(FieldTypeRestrictionEnum.NumberOfDoors, true),
			};
			await marketplaceDelegationRepository.UpdateMarketplaceDelegation_WithContext(carMarketplaceId, marketplaceDelegationId, new MarketplaceDelegationData(marketplace.Name, marketplace.ApiUrl, marketplace.MarketplaceId, marketplace.LogoUrl, marketplace.RecomendedBrowseNodes, restrictions), context);
			//act
			context.SaveChanges();

			marketplaceDelegation = marketplaceDelegationRepository.GetMarketplaceDelegationByIdQuery_WithContext(carMarketplaceId, marketplaceDelegationId, context);
			//assert
			marketplaceDelegation.Restrictions.Should().NotBeNull();
			marketplaceDelegation.Restrictions.Should().HaveCount(restrictions.Count);
            marketplaceDelegation.Restrictions[0].Required.Should().BeTrue();
			marketplaceDelegation.Restrictions[1].Required.Should().BeTrue();
		}

		private static DbContextOptions<SQLContext> CreateOptions()
        {
            SqliteConnection connection = CreateConnection();

            var options = new DbContextOptionsBuilder<SQLContext>()
                .UseSqlite(connection)
                .Options;
            return options;
        }

        private static SqliteConnection CreateConnection()
        {
            //Arrange
            var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
            var connection = new SqliteConnection(connectionStringBuilder.ToString());
            return connection;
        }
    }
}
