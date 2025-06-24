[Fact]
public async Task GetCampaignOffersByCampaignId_ShouldReturnExpected()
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
            SKU = "SKU-001",
            Car = new CarSQL("modelo", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>
            {
                new CampaignGroupCountryDelegationSQL(delegation, null, null)
            }
        };
        context.CampaignGroup.Add(group);

        var campaign = new CampaignSQL
        {
            Id = 200,
            OmegaId = "OMEGA-C",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer1 = new CampaignOfferSQL { Id = 1, QuoteId = "Q1", Campaign = campaign };
        var offer2 = new CampaignOfferSQL { Id = 2, QuoteId = "Q2", Campaign = campaign };
        var offer3 = new CampaignOfferSQL { Id = 3, QuoteId = "Q3", Campaign = new CampaignSQL { Id = 201, OmegaId = "OTHER", CampaignGroup = group } };

        context.CampaignOffer.AddRange(offer1, offer2, offer3);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetCampaignOffersByCampaignIdWithContext(context, 200);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.Should().OnlyContain(o => o.Campaign.Id == 200);
        result.Select(x => x.QuoteId).Should().Contain(new[] { "Q1", "Q2" });
    }
}
