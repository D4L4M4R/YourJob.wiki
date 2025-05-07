[Fact]
public void GetOrdersByLastUpdate_WhenCalled_ReturnsOrderList()
{
    // Arrange
    var expectedOrders = new List<OrderDocument> 
    { 
        OrderFactory.GetOrderDocument(), 
        OrderFactory.GetOrderDocument() 
    };
    DateTime aux = new DateTime(2025, 1, 1);
    string countrySource = "ES";

    mockOrdersRepository.Setup(x => x.GetOrdersByLastUpdate(aux, countrySource))
                        .Returns(expectedOrders);

    var sut = GetSut();

    // Act
    var result = sut.GetOrdersByLastUpdate(aux, countrySource);

    // Assert
    result.Should().BeEquivalentTo(expectedOrders);
}


[Fact]
public void GetOrdersByLastUpdate_WhenThrowsException_LogsAndThrows()
{
    // Arrange
    DateTime aux = new DateTime(2025, 1, 1);
    string countrySource = "ES";
    var ex = new Exception("db error");

    mockOrdersRepository.Setup(x => x.GetOrdersByLastUpdate(aux, countrySource))
                        .Throws(ex);

    var sut = GetSut();

    // Act
    Action act = () => sut.GetOrdersByLastUpdate(aux, countrySource);

    // Assert
    act.Should().Throw<Exception>().WithMessage("db error");

    mockLogger.Verify(x => x.WriteLog(
        "OrderService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains($"date {aux}") && msg.Contains(countrySource)),
        It.IsAny<string>(),
        It.IsAny<string>()), Times.Once);
}
