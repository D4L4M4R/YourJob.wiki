[Fact]
public async Task SendCampaignBus_WhenSendSucceeds_ShouldSaveServiceBusMessage()
{
    // Arrange
    var campaignFeed = new CampaignGroupFeeds.CampaignFeed
    {
        CampaignCountryId = "ES",
        LaunchDate = DateTime.UtcNow,
        OmegaId = "OMEGA123",
        GroupSKU = "SKU123",
        ParentSKU = "PSKU123",
        OwnerSubscriptionFilter = "FILTER"
    };

    var settings = new ServiceSettings { SendServiceBusMessage = true };
    _serviceSettings.Setup(x => x.Value).Returns(settings);

    _serviceBusGeneric
        .Setup(x => x.SendGenericMessageAsync("FILTER", It.IsAny<CampaignMessage>()))
        .ReturnsAsync(new Response { result = true, messageId = "msg1", messageBody = "{}" });

    _serviceBusMessageRepository
        .Setup(x => x.AddNewServiceBusMessageDataAsync(It.IsAny<ServiceBusMessageData>()))
        .Returns(Task.CompletedTask)
        .Verifiable();

    // Act
    var result = await _processResultCampaign.Object.SendCampaignBus(campaignFeed, "error", 1, "status");

    // Assert
    result.Should().BeTrue();
    _serviceBusMessageRepository.Verify();
}
