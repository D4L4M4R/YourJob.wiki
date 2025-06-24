[Fact]
public async Task ProcessSubmission_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var submissionId = "SUB-999";
        var newStatus = CampaignOfferStatus.Published.ToString();

        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Subscription = "SUB1", Name = "Spain" };
        var delegation = new CountryDelegationSQL(owner, new MarketplaceDelegationSQL("AMZ", "url", "AMZ", "-"));
        context.Owners.Add(owner);
        context.CountryDelegations.Add(delegation);

        var group = new CampaignGroupSQL
        {
            Id = 1,
            SKU = "SKU-PROC",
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
            OmegaId = "OMEGA-PROC",
            CampaignGroup = group
        };
        context.Campaigns.Add(campaign);

        var offer1 = new CampaignOfferSQL { Id = 1, SubmissionId = submissionId, Campaign = campaign };
        var offer2 = new CampaignOfferSQL { Id = 2, SubmissionId = submissionId, Campaign = campaign };
        var otherOffer = new CampaignOfferSQL { Id = 3, SubmissionId = "OTHER-ID", Campaign = campaign };

        context.CampaignOffer.AddRange(offer1, offer2, otherOffer);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        await repo.ProcessSubmissionWithContext(context, submissionId, newStatus);

        // Assert
        var updatedOffers = context.CampaignOffer.Where(o => o.SubmissionId == submissionId).ToList();
        updatedOffers.Should().HaveCount(2);
        updatedOffers.All(o => o.Status == newStatus).Should().BeTrue();

        var untouchedOffer = context.CampaignOffer.First(o => o.Id == 3);
        untouchedOffer.Status.Should().NotBe(newStatus);
    }
}
