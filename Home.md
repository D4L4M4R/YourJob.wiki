[Fact]
public async Task GetByLaunchDate_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var targetDate = new DateTime(2025, 6, 24);

        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Subscription = "SUB1", Name = "Spain" };
        var delegation = new CountryDelegationSQL(owner, new MarketplaceDelegationSQL("AMZ", "url", "AMZ", "-"));
        context.Owners.Add(owner);
        context.CountryDelegations.Add(delegation);

        var group = new CampaignGroupSQL
        {
            Id = 1,
            SKU = "SKU-LAUNCH",
            Car = new CarSQL("modelo", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>
            {
                new CampaignGroupCountryDelegationSQL(delegation, null, null)
            }
        };
        context.CampaignGroup.Add(group);

        var campaign = new CampaignSQL
        {
            Id = 1,
            OmegaId = "OMEGA-LAUNCH",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer1 = new CampaignOfferSQL { Id = 1, LaunchDate = targetDate, Campaign = campaign };
        var offer2 = new CampaignOfferSQL { Id = 2, LaunchDate = targetDate, Campaign = campaign };
        var offerOther = new CampaignOfferSQL { Id = 3, LaunchDate = new DateTime(2024, 1, 1), Campaign = campaign };

        context.CampaignOffer.AddRange(offer1, offer2, offerOther);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetByLaunchDateWithContext(context, targetDate);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.All(o => o.LaunchDate == targetDate).Should().BeTrue();
    }
}
