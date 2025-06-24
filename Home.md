[Fact]
public async Task GetCampaignOfferByIds_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Subscription = "SUB1", Name = "Spain" };
        var delegation = new CountryDelegationSQL(owner, new MarketplaceDelegationSQL("AMZ", "url", "AMZ", "-"));
        context.Owners.Add(owner);
        context.CountryDelegations.Add(delegation);

        var group = new CampaignGroupSQL
        {
            Id = 1,
            SKU = "SKU001",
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
            OmegaId = "OMEGA-123",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer1 = new CampaignOfferSQL
        {
            Id = 101,
            QuoteId = "Q101",
            Campaign = campaign
        };
        var offer2 = new CampaignOfferSQL
        {
            Id = 102,
            QuoteId = "Q102",
            Campaign = campaign
        };

        context.CampaignOffer.AddRange(offer1, offer2);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetCampaignOfferByIdsWithContext(context, new List<int> { 101, 102 });

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.Should().ContainSingle(x => x.Id == 101 && x.QuoteId == "Q101");
        result.Should().ContainSingle(x => x.Id == 102 && x.QuoteId == "Q102");
    }
}
