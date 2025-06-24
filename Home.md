[Fact]
public async Task GetCampaignOfferByQuoteId_ShouldReturnExpected()
{
    // Arrange
    var quoteId = "QUOTE-TEST";
    var campaignOmegaId = "OMEGA-001";

    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Creamos manualmente las entidades
        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Subscription = "SUB1", Name = "Spain" };
        var marketplace = new MarketplaceDelegationSQL("AMZ", "url", "AMZ", "-");
        var delegation = new CountryDelegationSQL(owner, marketplace);
        context.Owners.Add(owner);
        context.CountryDelegations.Add(delegation);

        var group = new CampaignGroupSQL
        {
            Id = 1,
            SKU = "SKU001",
            Car = new CarSQL("model", "brand", "type", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>
            {
                new CampaignGroupCountryDelegationSQL(delegation, null, null)
            }
        };
        context.CampaignGroup.Add(group);

        var campaign = new CampaignSQL
        {
            Id = 1,
            OmegaId = campaignOmegaId,
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer = new CampaignOfferSQL
        {
            Id = 1,
            QuoteId = quoteId,
            Campaign = campaign
        };
        context.CampaignOffer.Add(offer);

        // Esto sí garantiza que todas las tablas necesarias se han creado
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetCampaignOfferByQuoteIdWithContext(context, quoteId, campaignOmegaId);

        // Assert
        result.Should().NotBeNull();
        result.QuoteId.Should().Be(quoteId);
        result.Campaign.OmegaId.Should().Be(campaignOmegaId);
    }
}
