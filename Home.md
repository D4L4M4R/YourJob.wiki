[Fact]
public async Task GetCampaignsByCampaignGroupId_ShouldReturnExpected()
{
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Arrange
        var groupId = 1010;

        var group = new CampaignGroupSQL
        {
            Id = groupId,
            Car = new CarSQL("modelo", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>()
        };

        var otherGroup = new CampaignGroupSQL
        {
            Id = 2020,
            Car = new CarSQL("otro", "marca", "tipo", "desc", new CampaignParentSQL()),
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>()
        };

        context.CampaignGroup.AddRange(group, otherGroup);

        var campaign1 = new CampaignSQL { Id = 1, OmegaId = "OMEGA-A", CampaignGroup = group };
        var campaign2 = new CampaignSQL { Id = 2, OmegaId = "OMEGA-B", CampaignGroup = group };
        var otherCampaign = new CampaignSQL { Id = 3, OmegaId = "OMEGA-X", CampaignGroup = otherGroup };

        context.Campaigns.AddRange(campaign1, campaign2, otherCampaign);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetCampaigsByCampaignGroupIdWithContext(context, groupId);

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.All(c => c.CampaignGroup.Id == groupId).Should().BeTrue();
    }
}
