[Fact]
public async Task GetCampaignNotesWithContext_ShouldReturnCorrectNotes_WhenNotAdmin()
{
    // Arrange
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    var campaignId = "CAMPAIGN_2";
    var campaign = new CampaignSQL(campaignId, 0, "ES-1", new CountrySQL(), new CampaignGroupSQL(), "EUR");

    context.Campaigns.Add(campaign);
    context.CampaignNotes.AddRange(
        new CampaignNoteSQL(campaign, "user1", "Public note", false),
        new CampaignNoteSQL(campaign, "user1", "Private note", true),
        new CampaignNoteSQL(campaign, "user2", "Other public", false),
        new CampaignNoteSQL(campaign, "user2", "Other private", true)
    );
    context.SaveChanges();

    var repo = new CampaignRepository(null, null, null, null);

    // Act
    var result = await repo.GetCampaignNotesWithContext(context, campaignId, "user1", isAdmin: false);

    // Assert
    result.Should().HaveCount(3);
    result.All(n => n.User == "user1" || !n.IsPersonal).Should().BeTrue();
}
