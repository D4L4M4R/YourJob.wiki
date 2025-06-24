[Fact]
public async Task GetBySubmissionId_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var submissionId = "SUB-12345";

        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Subscription = "SUB1", Name = "Spain" };
        var delegation = new CountryDelegationSQL(owner, new MarketplaceDelegationSQL("AMZ", "url", "AMZ", "-"));
        context.Owners.Add(owner);
        context.CountryDelegations.Add(delegation);

        var group = new CampaignGroupSQL
        {
            Id = 1,
            SKU = "SKU-SUB",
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
            OmegaId = "OMEGA-SUB",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer1 = new CampaignOfferSQL
        {
            Id = 1,
            SubmissionId = submissionId,
            Campaign = campaign
        };
        var offer2 = new CampaignOfferSQL
        {
            Id = 2,
            SubmissionId = submissionId,
            Campaign = campaign
        };
        var offerOther = new CampaignOfferSQL
        {
            Id = 3,
            SubmissionId = "OTHER-SUBMISSION",
            Campaign = campaign
        };

        context.CampaignOffer.AddRange(offer1, offer2, offerOther);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetBySubmissionIdWithContext(context, submissionId);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.Should().OnlyContain(x => x.SubmissionId == submissionId);
    }
}
