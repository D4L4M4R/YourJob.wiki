[Fact]
public async Task CancelWithEvolutionAsync_ShouldReturnExpected()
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
            SKU = "SKU-CANCEL",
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
            OmegaId = "OMEGA-CANCEL",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer = new CampaignOfferSQL
        {
            Id = 500,
            QuoteId = "CANCEL-ME",
            Campaign = campaign
        };
        context.CampaignOffer.Add(offer);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        await repo.CancelWithEvolutionAsyncWithContext(context, offer.Id);

        // Assert
        var updated = context.CampaignOffer.First(x => x.Id == 500);
        updated.Should().NotBeNull();
        updated.Status.Should().Be(CampaignOfferStatus.Cancelled.ToString());
    }
}
