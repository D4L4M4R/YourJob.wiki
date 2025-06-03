[Theory]
[InlineData(null, true, "Published", true)]                   // success, create order
[InlineData("", true, "Published", true)]                     // success with empty error
[InlineData("Some error", true, "PublishingError", false)]    // error case, no order
[InlineData(null, false, "Published", false)]                 // createAutoOrder already false
public void ManageSubmitCampaignInAGroup_ShouldBehaveAsExpected(
    string errorDetail,
    bool initialCreateAutoOrder,
    string expectedStatus,
    bool expectOrderCreated)
{
    // Arrange
    var delegation = new CountryDelegationFeed();
    var campaign = new CampaignGroupSubmission.CampaignSubmission
    {
        ValidationStatus = CampaignStatus.Created.ToString()
    };

    var campaignGroupSubmission = new CampaignGroupSubmission
    {
        Campaigns = new List<CampaignGroupSubmission.CampaignSubmission> { campaign }
    };

    var campaignsToCreateOrder = new List<CampaignGroupSubmission.CampaignSubmission>();
    var createAutoOrder = initialCreateAutoOrder;

    var service = new Mock<ProcessFeedOtherCampaignOperations> { CallBase = true };

    // Act
    var result = service.Object.ManageSubmitCampaignInAGroup(
        errorDetail,
        campaignGroupSubmission,
        campaignsToCreateOrder,
        ref createAutoOrder,
        delegation,
        CampaignMarketplaceStatus.PublishingPendingToProcess);

    // Assert
    result.Should().Be(CampaignActions.PublishCampaignMarketplace);
    delegation.PublicationStatus.Should().Be(expectedStatus);

    if (expectedStatus == CampaignMarketplaceStatus.Published.ToString())
        delegation.PublicationDate.Should().NotBeNull();
    else
        delegation.PublicationDate.Should().BeNull();

    campaignsToCreateOrder.Count.Should().Be(expectOrderCreated ? 1 : 0);
}
