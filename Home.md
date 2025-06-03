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

    var processor = new ProcessFeedOtherCampaignOperations(
        _campaignGroupRepository.Object,
        _requestRepository.Object,
        _campaignRepository.Object,
        _campaignNotificationManager.Object,
        _orderRepository.Object,
        _serviceBusMessageRepository.Object,
        _mapper.Object,
        _plasmaLogger.Object,
        _countryRepository.Object,
        _queue.Object,
        _campaignSubmitHelper.Object,
        _serviceBusQueueSender.Object,
        _partnerService.Object);

    // Act
    var method = typeof(ProcessFeedOtherCampaignOperations)
        .GetMethod("ManageCancelCampaign", BindingFlags.NonPublic | BindingFlags.Instance);

    method.Invoke(processor, new object[] { errorDetail, delegation, currentStatus });

    // Assert
    delegation.PublicationStatus.Should().Be(expectedPublicationStatus);

    if (shouldSetCancelDate)
        delegation.CancelPublicationDate.Should().NotBeNull();
    else
        delegation.CancelPublicationDate.Should().BeNull();
}

public static IEnumerable<object[]> GetManageCancelCampaignTestData()
{
    yield return new object[]
    {
        CampaignMarketplaceStatus.CancellationRequested,
        "",
        CampaignMarketplaceStatus.Cancelled.ToString(),
        true
    };
    yield return new object[]
    {
        CampaignMarketplaceStatus.CancellationRequested,
        "error",
        CampaignMarketplaceStatus.CancelError.ToString(),
        false
    };
    yield return new object[]
    {
        CampaignMarketplaceStatus.Published,
        "",
        CampaignMarketplaceStatus.Published.ToString(),
        false
    };
    yield return new object[]
    {
        CampaignMarketplaceStatus.UpdatingStock,
        "error",
        CampaignMarketplaceStatus.UpdatingStock.ToString(),
        false
    };
}
