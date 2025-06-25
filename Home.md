[Fact]
public async Task GetMarketplaceTypeByCountryDelegationId_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var expectedType = "AMAZON";
        var marketplace = new MarketplaceDelegationSQL(expectedType, "https://url.com", expectedType, "-");
        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Name = "Spain", Subscription = "SUB" };
        var delegation = new CountryDelegationSQL(owner, marketplace) { Id = 42 };

        context.Owners.Add(owner);
        context.MarketplaceDelegations.Add(marketplace);
        context.CountryDelegations.Add(delegation);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetMarketplaceTypeByCountryDelegationIdWithContext(context, delegation.Id);

        // Assert
        result.Should().Be(expectedType);
    }
}
