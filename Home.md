[Fact]
public async Task GetByDueDate_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var expectedDate = new DateTime(2025, 7, 1);

        var group = new CampaignGroupSQL
        {
            Id = 1,
            Car = new CarSQL("modelo", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>()
        };

        context.CampaignGroup.Add(group);

        var campaign = new CampaignSQL
        {
            Id = 1,
            OmegaId = "OMEGA-DUE",
            CampaignGroup = group
        };

        context.Campaigns.Add(campaign);

        var offerMatch1 = new CampaignOfferSQL { Id = 1, DueDate = expectedDate, Campaign = campaign };
        var offerMatch2 = new CampaignOfferSQL { Id = 2, DueDate = expectedDate, Campaign = campaign };
        var offerOther = new CampaignOfferSQL { Id = 3, DueDate = new DateTime(2024, 1, 1), Campaign = campaign };

        context.CampaignOffer.AddRange(offerMatch1, offerMatch2, offerOther);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetByDueDateWithContext(context, expectedDate);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.All(o => o.DueDate == expectedDate).Should().BeTrue();
    }
}
