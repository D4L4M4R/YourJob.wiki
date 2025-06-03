[Theory]
[MemberData(nameof(GetManageCancelCampaignTestData))]
public void ManageCancelCampaign_ShouldSetCorrectPublicationStatusAndDate(
    CampaignMarketplaceStatus currentStatus,
    string errorDetail,
    string expectedPublicationStatus,
    bool shouldSetCancelDate)
{
    // Arrange
    var delegation = new CampaignGroupFeeds.CountryDelegationFeed();

    // Act
    _processFeedStockCampaign.Object.ManageCancelCampaign(errorDetail, delegation, currentStatus);

    // Assert
    delegation.PublicationStatus.Should().Be(expectedPublicationStatus);

    if (shouldSetCancelDate)
        delegation.CancelPublicationDate.Should().NotBeNull();
    else
        delegation.CancelPublicationDate.Should().BeNull();
}
