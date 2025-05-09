protected async Task DeleteOrder(OrderDocument orderCosmos)
{
    try
    {
        await _ordersRepository.DeleteAsync(orderCosmos.Id, orderCosmos.CountrySource);
    }
    catch (Exception ex)
    {
        _logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error,
            errorDescription: $"Order Id '{orderCosmos.MarketplaceOrderId}' already exists: " + ex.Message,
            exceptionMessage: CustomJsonConvert.SerializeObject(ex));
    }
}


[Fact]
public async Task DeleteOrder_WhenNoException_DeletesOrder()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();

    var service = GetTestableOrderServiceBase();

    // Act
    await service.CallDeleteOrder(order);

    // Assert
    _ordersRepository.Verify(x => x.DeleteAsync(order.Id, order.CountrySource), Times.Once);
    _logService.VerifyNoOtherCalls();
}


[Fact]
public async Task DeleteOrder_WhenExceptionThrown_LogsErrorButDoesNotThrow()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();

    _ordersRepository.Setup(x => x.DeleteAsync(order.Id, order.CountrySource))
        .Throws(new Exception("Delete failed"));

    var service = GetTestableOrderServiceBase();

    // Act
    var act = async () => await service.CallDeleteOrder(order);

    // Assert
    await act.Should().NotThrowAsync();

    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("already exists") && msg.Contains(order.MarketplaceOrderId)),
        It.Is<string>(msg => msg.Contains("Delete failed"))), Times.Once);
}
