[Fact]
public async Task GetCampaignNotesWithContext_ShouldReturnAllNotes_WhenAdmin()
{
    // Arrange
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    var campaignId = "CAMPAIGN_1";
    var user1 = "user1";
    var user2 = "user2";

    var campaign = new CampaignSQL("CAMPAIGN_1", 0, "ES-1", new CountrySQL(), new CampaignGroupSQL(), "EUR");
    context.Campaigns.Add(campaign);
    context.CampaignNotes.AddRange(
        new CampaignNoteSQL(campaign, user1, "Public note", false),
        new CampaignNoteSQL(campaign, user1, "Private note", true),
        new CampaignNoteSQL(campaign, user2, "Other user public", false),
        new CampaignNoteSQL(campaign, user2, "Other user private", true)
    );
    context.SaveChanges();

    var repo = new CampaignRepository(null, null, null, null);

    // Act
    var result = await repo.GetCampaignNotesWithContext(context, campaignId, "admin", isAdmin: true);

    // Assert
    result.Should().HaveCount(4);
}
