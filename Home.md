[Fact]
public void GetOrderByInternalIdCountrySource_WhenCalled_ReturnsOrderDocument()
{
    // Arrange
    var expectedOrder = OrderFactory.GetOrderDocument();

    mockOrdersRepository.Setup(x => x.GetOrderByInternalIdCountrySource("op123", "ES"))
                        .Returns(expectedOrder);

    var sut = GetSut();

    // Act
    var result = sut.GetOrderByInternalIdCountrySource("op123", "ES");

    // Assert
    result.Should().Be(expectedOrder);
}


[Fact]
public void GetOrderByInternalIdCountrySource_WhenThrowsException_LogsAndThrows()
{
    // Arrange
    var ex = new Exception("cosmos error");

    mockOrdersRepository.Setup(x => x.GetOrderByInternalIdCountrySource("op123", "ES"))
                        .Throws(ex);

    var sut = GetSut();

    // Act
    Action act = () => sut.GetOrderByInternalIdCountrySource("op123", "ES");

    // Assert
    act.Should().Throw<Exception>();

    mockLogger.Verify(x => x.WriteLog(
        "OrderService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("op123") && msg.Contains("ES")),
        It.IsAny<string>(),
        It.IsAny<string>()), Times.Once);
}
