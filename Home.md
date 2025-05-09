[Fact]
public void CreateOrderInternally_WhenSuccess_ReturnsOrder()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(false);

    _ordersRepository.Setup(x => x.AddAsync(order)).ReturnsAsync(order);

    // Act
    var result = service.CallCreateOrderInternally(order);

    // Assert
    result.Should().Be(order);
    _ordersRepository.Verify(x => x.AddAsync(order), Times.Once);
}


[Fact]
public void CreateOrderInternally_WhenOrderExists_ThrowsInvalidOperationException()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(true);

    // Act
    Action act = () => service.CallCreateOrderInternally(order);

    // Assert
    act.Should().Throw<InvalidOperationException>()
       .WithMessage($"*{order.MarketplaceOrderId}*");

    _ordersRepository.Verify(x => x.AddAsync(It.IsAny<OrderDocument>()), Times.Never);
}

[Fact]
public void CreateOrderInternally_WhenCosmosConflictException_LogsAndThrows()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();
    var ex = new CosmosException("conflict", HttpStatusCode.Conflict, 0, "", 0);

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(false);

    _ordersRepository.Setup(x => x.AddAsync(order)).Throws(ex);

    // Act
    Action act = () => service.CallCreateOrderInternally(order);

    // Assert
    act.Should().Throw<CosmosException>().Where(e => e.StatusCode == HttpStatusCode.Conflict);

    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.OrdersReceived,
        It.Is<string>(msg => msg.Contains(order.MarketplaceOrderId)),
        It.Is<string>(msg => msg.Contains("conflict"))));
}

[Fact]
public void CreateOrderInternally_WhenException_LogsAndThrows()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();
    var ex = new Exception("generic error");

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(false);

    _ordersRepository.Setup(x => x.AddAsync(order)).Throws(ex);

    // Act
    Action act = () => service.CallCreateOrderInternally(order);

    // Assert
    act.Should().Throw<Exception>().WithMessage("generic error");

    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error storing the order")),
        It.Is<string>(msg => msg.Contains("generic error"))));
}
