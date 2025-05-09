Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS0507	'TestableOrderServiceBase.CheckIfOrderExists(OrderDocument)': cannot change access modifiers when overriding 'protected internal' inherited member 'OrderServiceBase.CheckIfOrderExists(OrderDocument)'	OmegaPartnerAPI.IntegrationsTests	C:\Projects\Omega-Partner-API\OmegaPartnerAPI\OmegaPartnerAPI.IntegrationsTests\Services\OrderServiceBaseTests_L0.cs	482	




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
