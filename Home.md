[Fact]
public async Task DeleteCampaignNoteWithContext_ShouldRemoveNote_WhenUserIsOwner()
{
    // Arrange
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    var campaign = new CampaignSQL("CAMPAIGN_5", 0, "ES-1", new CountrySQL(), new CampaignGroupSQL(), "EUR");
    context.Campaigns.Add(campaign);

    var note = new CampaignNoteSQL(campaign, "user1", "To delete", false);
    context.CampaignNotes.Add(note);
    context.SaveChanges();

    var repo = new CampaignRepository(null, null, null, null);

    // Act
    await repo.DeleteCampaignNoteWithContext(context, note.Id, "user1", isAdmin: false);

    // Assert
    context.CampaignNotes.Find(note.Id).Should().BeNull();
}
