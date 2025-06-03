[Theory]
[InlineData(CampaignMarketplaceStatus.CancellationRequested, "", CampaignMarketplaceStatus.Cancelled, true)]
[InlineData(CampaignMarketplaceStatus.CancellationRequested, "error", CampaignMarketplaceStatus.CancelError, false)]
[InlineData(CampaignMarketplaceStatus.Published, "", CampaignMarketplaceStatus.Published, false)]
[InlineData(CampaignMarketplaceStatus.UpdatingStock, "error", CampaignMarketplaceStatus.UpdatingStock, false)]
public void ManageCancelCampaign_ShouldUpdatePublicationStatusAndCancelDate(
    CampaignMarketplaceStatus currentStatus,
    string errorDetail,
    CampaignMarketplaceStatus expectedStatus,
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
    delegation.PublicationStatus.Should().Be(expectedStatus.ToString());

    if (shouldSetCancelDate)
        delegation.CancelPublicationDate.Should().NotBeNull();
    else
        delegation.CancelPublicationDate.Should().BeNull();
}
