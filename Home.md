[Fact]
public async Task GetCampaignNoteWithContext_ShouldReturnNote_IfUserIsOwnerOrAdmin()
{
    // Arrange
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    var campaign = new CampaignSQL("CAMPAIGN_3", 0, "ES-1", new CountrySQL(), new CampaignGroupSQL(), "EUR");
    context.Campaigns.Add(campaign);

    var note = new CampaignNoteSQL(campaign, "user1", "My note", true);
    context.CampaignNotes.Add(note);
    context.SaveChanges();

    var repo = new CampaignRepository(null, null, null, null);

    // Act
    var asAdmin = await repo.GetCampaignNoteWithContext(context, "CAMPAIGN_3", note.Id, "other", isAdmin: true);
    var asOwner = await repo.GetCampaignNoteWithContext(context, "CAMPAIGN_3", note.Id, "user1", isAdmin: false);
    var asOther = await repo.GetCampaignNoteWithContext(context, "CAMPAIGN_3", note.Id, "user2", isAdmin: false);

    // Assert
    asAdmin.Should().NotBeNull();
    asOwner.Should().NotBeNull();
    asOther.Should().BeNull();
}
