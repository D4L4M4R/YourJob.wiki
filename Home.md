[Fact]
public void GetViewAmzMkSettlementsReportWithContext_ShouldReturnFilteredResults()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var settlement1 = new AmzMKSettlemetsReportView
    {
        MarketplaceId = "ES",
        SettlementStartDate = new DateTime(2024, 01, 01)
    };
    var settlement2 = new AmzMKSettlemetsReportView
    {
        MarketplaceId = "ES",
        SettlementStartDate = new DateTime(2024, 01, 10)
    };
    var settlement3 = new AmzMKSettlemetsReportView
    {
        MarketplaceId = "FR",
        SettlementStartDate = new DateTime(2024, 01, 15)
    };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.AmzMKSettlemetsReportView.AddRange(settlement1, settlement2, settlement3);
        context.SaveChanges();

        // Act
        var result = _viewsRepository.Object.GetViewAmzMkSettlementsReportWithContext(context, "ES", new DateTime(2024, 01, 05));

        // Assert
        result.Should().HaveCount(1);
        result.First().MarketplaceId.Should().Be("ES");
        result.First().SettlementStartDate.Should().Be(new DateTime(2024, 01, 10));
    }
}

[Fact]
public void GetViewAmzPaySettlementsReportWithContext_ShouldReturnFilteredResults()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var pay1 = new AmzPaySettlemetsReportView
    {
        MarketplaceId = "ES",
        SettlementStartDate = new DateTime(2024, 02, 01)
    };
    var pay2 = new AmzPaySettlemetsReportView
    {
        MarketplaceId = "IT",
        SettlementStartDate = new DateTime(2024, 02, 10)
    };
    var pay3 = new AmzPaySettlemetsReportView
    {
        MarketplaceId = "ES",
        SettlementStartDate = new DateTime(2024, 01, 25)
    };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.AmzPaySettlemetsReportView.AddRange(pay1, pay2, pay3);
        context.SaveChanges();

        // Act
        var result = _viewsRepository.Object.GetViewAmzPaySettlementsReportWithContext(context, "ES", new DateTime(2024, 01, 30));

        // Assert
        result.Should().HaveCount(1);
        result.First().MarketplaceId.Should().Be("ES");
        result.First().SettlementStartDate.Should().Be(new DateTime(2024, 02, 01));
    }
}
