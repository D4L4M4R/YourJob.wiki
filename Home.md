[Fact]
public void FillOrderPatchDataBase_WithOrderPartnerPatchCommand_ShouldCallMapperAndFillMethod()
{
    // Arrange
    var service = CreateDefaultServices();
    var orderSQL = new OrderSQL();
    var command = new OrderPartnerPatchCommand();

    _mapper.Setup(m => m.Map<OrderSQL>(command)).Returns(orderSQL);
    _orderRepository.Setup(o => o.FillOrderPatchDataBase(orderSQL, command)).Verifiable();

    // Act
    service.Object.FillOrderPatchDataBase(command);

    // Assert
    _mapper.Verify(m => m.Map<OrderSQL>(command), Times.Once);
    _orderRepository.Verify(o => o.FillOrderPatchDataBase(orderSQL, command), Times.Once);
}

[Fact]
public void SendOrderResultsToBus_ShouldCallRepositoryAndLog()
{
    // Arrange
    var service = CreateDefaultServices();
    var order = new OrderSQL();

    _orderCosmosRepository.Setup(x => x.SendOrderResultsToBus(order)).Verifiable();

    // Act
    service.Object.SendOrderResultsToBus(order);

    // Assert
    _orderCosmosRepository.Verify(x => x.SendOrderResultsToBus(order), Times.Once);
    _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), LogCodes.Info, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
}

[Fact]
public void SendOrderResultsToBus_WithException_ShouldLogError()
{
    // Arrange
    var service = CreateDefaultServices();
    var order = new OrderSQL();
    _orderCosmosRepository.Setup(x => x.SendOrderResultsToBus(order)).Throws(new Exception("Bus error"));

    // Act
    service.Object.SendOrderResultsToBus(order);

    // Assert
    _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), LogCodes.Error, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
}

[Fact]
public void DeliverPartnerOrder_ShouldCallDeliverOrderWithPartnerFlag()
{
    // Arrange
    var order = new OrderSQL();
    var service = new Mock<OrderService>(_orderRepository.Object, _orderCosmosRepository.Object, _plasmaLogger.Object, _mapper.Object, _modifiedFieldsClient.Object)
    {
        CallBase = true
    };

    service.Setup(x => x.DeliverOrder(order, true)).Verifiable();

    // Act
    service.Object.DeliverPartnerOrder(order);

    // Assert
    service.Verify(x => x.DeliverOrder(order, true), Times.Once);
}
