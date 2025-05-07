[Fact]
public void GetOrderByIdMarketplaceId_WhenCalled_ReturnsOrderDocument()
{
    // Arrange
    var expectedOrder = OrderFactory.GetOrderDocument();

    mockOrdersRepository.Setup(x => x.GetOrderByOrderMarketplaceId("order123", "marketplace1"))
                        .Returns(expectedOrder);

    var sut = GetSut();

    // Act
    var result = sut.GetOrderByIdMarketplaceId("order123", "marketplace1");

    // Assert
    result.Should().Be(expectedOrder);
}


[Fact]
public void GetOrderByIdMarketplaceId_WhenThrowsException_LogsAndThrows()
{
    // Arrange
    var ex = new Exception("error");

    mockOrdersRepository.Setup(x => x.GetOrderByOrderMarketplaceId(It.IsAny<string>(), It.IsAny<string>()))
                        .Throws(ex);

    var sut = GetSut();

    // Act
    Action act = () => sut.GetOrderByIdMarketplaceId("order123", "marketplace1");

    // Assert
    act.Should().Throw<Exception>();
    mockLogger.Verify(x => x.WriteLog(
        "OrderService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("order123") && msg.Contains("marketplace1")),
        It.IsAny<string>(),
        It.IsAny<string>()), Times.Once);
}
