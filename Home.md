[Fact]
public async Task GetNoCancelledOffersByCampaignGroupId_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var groupId = 999;

        var owner = new OwnerSQL { Id = 1, CountryCode = "ES", Subscription = "SUB1", Name = "Spain" };
        var group = new CampaignGroupSQL
        {
            Id = groupId,
            Car = new CarSQL("modelo", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>()
        };
        context.Owners.Add(owner);
        context.CampaignGroup.Add(group);

        var campaign1 = new CampaignSQL { Id = 1, OmegaId = "OMEGA1", CampaignGroup = group };
        var campaign2 = new CampaignSQL { Id = 2, OmegaId = "OMEGA2", CampaignGroup = group };
        context.Campaigns.AddRange(campaign1, campaign2);

        var offerActive = new CampaignOfferSQL { Id = 1, Campaign = campaign1, Status = CampaignOfferStatus.Created.ToString() };
        var offerPublished = new CampaignOfferSQL { Id = 2, Campaign = campaign2, Status = CampaignOfferStatus.Published.ToString() };
        var offerCancelled = new CampaignOfferSQL { Id = 3, Campaign = campaign1, Status = CampaignOfferStatus.Cancelled.ToString() };

        context.CampaignOffer.AddRange(offerActive, offerPublished, offerCancelled);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetNoCancelledOffersByCampaignGroupIdWithContext(context, groupId);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.All(o => o.Status != CampaignOfferStatus.Cancelled.ToString()).Should().BeTrue();
    }
}
