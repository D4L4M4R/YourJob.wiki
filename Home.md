[Fact]
public void GetViewAmzMkSettlementsReportWithContext_ShouldReturnFilteredResults()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var fromDate = new DateTime(2024, 01, 01);
    var toDate = new DateTime(2024, 01, 20);

    var settlement1 = new AmzMKSettlemetsReportViewSQL
    {
        CountryDelegationId = 1,
        PostedDate = new DateTime(2024, 01, 05)
    };
    var settlement2 = new AmzMKSettlemetsReportViewSQL
    {
        CountryDelegationId = 1,
        PostedDate = new DateTime(2024, 01, 15)
    };
    var settlement3 = new AmzMKSettlemetsReportViewSQL
    {
        CountryDelegationId = 2,
        PostedDate = new DateTime(2024, 01, 10)
    };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.AmzMKSettlemetsReportView.AddRange(settlement1, settlement2, settlement3);
        context.SaveChanges();

        // Act
        var result = _viewsRepository.Object.GetViewAmzMkSettlementsReportWithContext(context, 1, fromDate, toDate);

        // Assert
        result.Should().HaveCount(2);
        result.All(x => x.CountryDelegationId == 1).Should().BeTrue();
        result.All(x => x.PostedDate >= fromDate && x.PostedDate <= toDate).Should().BeTrue();
    }
}


[Fact]
public void GetViewAmzPaySettlementsReportWithContext_ShouldReturnFilteredResults()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var fromDate = new DateTime(2024, 02, 01);
    var toDate = new DateTime(2024, 02, 20);

    var pay1 = new AmzPaySettlemetsReportViewSQL
    {
        CountryDelegationId = 1,
        TransactionPostedDate = "2024-02-05"
    };
    var pay2 = new AmzPaySettlemetsReportViewSQL
    {
        CountryDelegationId = 1,
        TransactionPostedDate = "2024-02-15"
    };
    var pay3 = new AmzPaySettlemetsReportViewSQL
    {
        CountryDelegationId = 2,
        TransactionPostedDate = "2024-02-10"
    };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.AmzPaySettlemetsReportView.AddRange(pay1, pay2, pay3);
        context.SaveChanges();

        // Act
        var result = _viewsRepository.Object.GetViewAmzPaySettlementsReportWithContext(context, 1, fromDate, toDate);

        // Assert
        result.Should().HaveCount(2);
        result.All(x => x.CountryDelegationId == 1).Should().BeTrue();
        result.Select(x => DateTime.Parse(x.TransactionPostedDate)).All(d => d >= fromDate && d <= toDate).Should().BeTrue();
    }
}
