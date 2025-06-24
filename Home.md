[Fact]
public async Task GetCampaignOfferById_ShouldReturnExpected()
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
            SKU = "SKU-GETID",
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
            OmegaId = "OMEGA-ID",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer = new CampaignOfferSQL
        {
            Id = 123,
            QuoteId = "GETBYID-QUOTE",
            Campaign = campaign
        };

        context.CampaignOffer.Add(offer);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetCampaignOfferByIdWithContext(context, 123);

        // Assert
        result.Should().NotBeNull();
        result.Id.Should().Be(123);
        result.QuoteId.Should().Be("GETBYID-QUOTE");
        result.Campaign.OmegaId.Should().Be("OMEGA-ID");
    }
}
