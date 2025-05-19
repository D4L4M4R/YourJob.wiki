[Fact]
public async Task DeleteCampaignNote_WithValidData_ShouldCallRepositoryDeleteOnce()
{
    // Arrange
    var campaignId = "CAMPAIGN123";
    var noteId = 42;
    var user = "user123";
    var isAdmin = false;

    _campaignRepository.Setup(x => x.DeleteCampaignNote(campaignId, noteId, user, isAdmin))
        .Returns(Task.CompletedTask)
        .Verifiable();

    // Act
    await _campaignService.Object.DeleteCampaignNote(campaignId, noteId, user, isAdmin);

    // Assert
    _campaignRepository.Verify(x => x.DeleteCampaignNote(campaignId, noteId, user, isAdmin), Times.Once);
}

_campaignRepository.Verify(x =>
    x.DeleteCampaignNote(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<bool>()),
    Times.Once);
