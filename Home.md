[Fact]
public async Task UpdateCampaignNoteWithContext_ShouldUpdateNoteContent_WhenUserIsOwner()
{
    // Arrange
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    var campaign = new CampaignSQL("CAMPAIGN_4", 0, "ES-1", new CountrySQL(), new CampaignGroupSQL(), "EUR");
    context.Campaigns.Add(campaign);

    var note = new CampaignNoteSQL(campaign, "user1", "Old content", false);
    context.CampaignNotes.Add(note);
    context.SaveChanges();

    var repo = new CampaignRepository(null, null, null, null);

    // Act
    var updated = new CampaignNoteSQL(campaign, "user1", "New content", false);
    updated.SetId(note.Id); // necesitas que el ID coincida
    await repo.UpdateCampaignNoteWithContext(context, updated, "user1", isAdmin: false);

    // Assert
    var fromDb = context.CampaignNotes.Find(note.Id);
    fromDb.Content.Should().Be("New content");
}
