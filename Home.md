[Fact]
public void GetViewAmzPaySettlementsReportWithContext_ShouldReturnFilteredResults()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var pay1 = new AmzPaySettlemetsReportView
    {
        CountryDelegationId = 1,
        TransactionPostedDate = "2024-02-01"
    };
    var pay2 = new AmzPaySettlemetsReportView
    {
        CountryDelegationId = 2,
        TransactionPostedDate = "2024-02-10"
    };
    var pay3 = new AmzPaySettlemetsReportView
    {
        CountryDelegationId = 1,
        TransactionPostedDate = "2024-01-25"
    };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.AmzPaySettlemetsReportView.AddRange(pay1, pay2, pay3);
        context.SaveChanges();

        // Act
        var result = _viewsRepository.Object.GetViewAmzPaySettlementsReportWithContext(context, 1, new DateTime(2024, 01, 30), new DateTime(2024, 02, 05));

        // Assert
        result.Should().HaveCount(1);
        result.First().CountryDelegationId.Should().Be(1);
        result.First().TransactionPostedDate.Should().Be("2024-02-01");
    }
}