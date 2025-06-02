[Fact]
public void ChangeOrderStatusPartner_ShouldReturnOrderAndNotThrow()
{
    //Arrange             
    var order = FillOrderSQL(partnerType: true);
    var service = CreateDefaultServices();
    string stockWarning;
    _orderRepository.Setup(x => x.ManageChangeOrderStatus(It.IsAny<OrderPatchBase>(), out It.Ref<string>.IsAny, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>()))
        .Returns(true);

    //Act
    var result = service.Object.ChangeOrderStatusPartner(FillOrder(order));

    //Assert
    result.Should().NotBeNull();
}

[Fact]
public void ChangeOrderStatusPartner_WithException_ShouldThrowAndLog()
{
    //Arrange             
    var order = FillOrderSQL(partnerType: true);
    var service = CreateDefaultServices();
    _orderRepository.Setup(x => x.ManageChangeOrderStatus(It.IsAny<OrderPatchBase>(), out It.Ref<string>.IsAny, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>()))
        .Throws(new Exception("Partner error"));

    //Act
    var result = service.Object.ChangeOrderStatusPartner(FillOrder(order));

    //Assert
    result.Should().NotBeNull();
    _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
}
