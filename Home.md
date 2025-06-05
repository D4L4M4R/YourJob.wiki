[Fact]
public async Task SendCampaignBus_WhenSendFails_ShouldLogError()
{
    // Arrange
    var campaignFeed = new CampaignGroupFeeds.CampaignFeed("OMEGA123", 1, "ES", "ES", "FILTER", "ES", "SKU123", 1, "Error", DateTime.UtcNow, DateTime.UtcNow.AddDays(3), "PSKU", "Created");
    var settings = new ServiceSettings { SendServiceBusMessage = true };

    _serviceSettings.Setup(x => x.Value).Returns(settings);

    _serviceBusGeneric
        .Setup(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>()))
        .ReturnsAsync(new Response { result = false, message = "Failed to send" });

    // Act
    var result = await _processResultCampaign.Object.SendCampaignBus(campaignFeed, "ErrorMessage", 1, "status");

    // Assert
    result.Should().BeFalse();

    _plasmaLogger.Verify(x => x.WriteLog(
        campaignFeed.OmegaId,
        LogCodes.Error,
        It.IsAny<string>(),
        It.Is<string>(msg => msg.Contains("Error sending campaign to bus"))
    ), Times.Once);
}
