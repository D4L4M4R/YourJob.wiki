[Fact]
public async Task GetCampaignOfferByQuoteId_ShouldReturnExpected()
{
    var quoteId = "QUOTE-TEST";
    var campaignOmegaId = "OMEGA-001";
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using var context = new SQLContext(options);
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
        _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>
        {
            new CampaignGroupCountryDelegationSQL(delegation, null, null)
        },
        Car = new CarSQL("model", "brand", "type", "desc", new CampaignParentSQL())
    };

    var campaign = new CampaignSQL
    {
        Id = 1,
        OmegaId = campaignOmegaId,
        CampaignGroup = group
    };

    var offer = new CampaignOfferSQL
    {
        Id = 1,
        QuoteId = quoteId,
        Campaign = campaign
    };

    context.CampaignOffer.Add(offer);
    context.SaveChanges();

    var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

    // Act
    var result = await repo.GetCampaignOfferByQuoteIdWithContext(context, quoteId, campaignOmegaId);

    // Assert
    result.Should().NotBeNull();
    result.QuoteId.Should().Be(quoteId);
    result.Campaign.OmegaId.Should().Be(campaignOmegaId);
}
