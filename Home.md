[Fact]
public async Task GetOffersByCampaignGroupId_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var groupId = 2025;

        var group = new CampaignGroupSQL
        {
            Id = groupId,
            Car = new CarSQL("modelo", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>()
        };

        var otherGroup = new CampaignGroupSQL
        {
            Id = 999,
            Car = new CarSQL("otro", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>()
        };

        context.CampaignGroup.AddRange(group, otherGroup);

        var campaign1 = new CampaignSQL { Id = 1, OmegaId = "OMEGA-1", CampaignGroup = group };
        var campaign2 = new CampaignSQL { Id = 2, OmegaId = "OMEGA-2", CampaignGroup = group };
        var campaignOther = new CampaignSQL { Id = 3, OmegaId = "OMEGA-X", CampaignGroup = otherGroup };
        context.Campaigns.AddRange(campaign1, campaign2, campaignOther);

        var offer1 = new CampaignOfferSQL { Id = 1, Campaign = campaign1 };
        var offer2 = new CampaignOfferSQL { Id = 2, Campaign = campaign2 };
        var offerOther = new CampaignOfferSQL { Id = 3, Campaign = campaignOther };

        context.CampaignOffer.AddRange(offer1, offer2, offerOther);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetOffersByCampaignGroupIdWithContext(context, groupId);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.Select(o => o.Campaign.CampaignGroup.Id).Distinct().Single().Should().Be(groupId);
    }
}
