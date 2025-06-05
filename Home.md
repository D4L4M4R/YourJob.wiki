[Fact]
public async Task SendCampaignBus_WhenSendThrows_ShouldCatchAndLog()
{
    // Arrange
    var campaignFeed = new CampaignFeed("OMEGA123", 1, "ES", "ES", "FILTER", "ES", "SKU123", 1, "Error", DateTime.UtcNow, DateTime.UtcNow.AddDays(3), "PSKU", "Created");
    var settings = new ServiceSettings { SendServiceBusMessage = true };

    _serviceSettings.Setup(x => x.Value).Returns(settings);

    _serviceBusGeneric
        .Setup(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>()))
        .ThrowsAsync(new Exception("Send failed"));

    // Act
    var result = await _processResultCampaign.Object.SendCampaignBus(campaignFeed, "ErrorMessage", 1, "status");

    // Assert
    result.Should().BeFalse();

    _plasmaLogger.Verify(x => x.WriteLog(
        campaignFeed.OmegaId,
        LogCodes.Error,
        It.IsAny<string>(),
        It.Is<string>(msg => msg.Contains("Send failed"))
    ), Times.Once);
}
