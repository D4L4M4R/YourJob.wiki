[Fact]
public async Task SendOrderResultsToBus_ShouldCallRepositoryAndLog()
{
    // Arrange
    var service = CreateDefaultServices();

    var orderMessage = new OrderMessage(
        Actions.OrderActions.Create,
        "ES",
        "MK001",
        "Order001",
        "Partner001",
        DateTime.Now,
        DateTime.Now,
        123,
        "User",
        "Status",
        456,
        "Reason",
        10.5,
        12,
        3,
        99.99,
        "Details",
        "Notes",
        new List<string> { "Item1", "Item2" },
        "Channel"
    );

    List<ProcessBusBase> busOrders = new List<ProcessBusBase>()
    {
        new ProcessBusBase
        {
            Locale = "ES",
            BusEntity = orderMessage
        },
        new ProcessBusBase
        {
            Locale = "ES",
            BusEntity = orderMessage
        }
    };

    _serviceSettings.Value.SendServiceBusMessage = true;

    topicSender.Setup(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>()))
        .ReturnsAsync(new Response { result = true, messageId = "id", messageBody = "body" });

    // Act
    await service.Object.SendOrderResultsToBus(busOrders, "ES", 1, 1);

    // Assert
    topicSender.Verify(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>()), Times.Exactly(2));
    _serviceBusMessageRepository.Verify(p => p.AddNewServiceBusMessageDataAsync(It.IsAny<ServiceBusMessageData>()), Times.Exactly(2));
}
