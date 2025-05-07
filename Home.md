[Fact]
public void GetOrderById_WhenOmegaIdIsTrue_CallsGetOrderByInternalIdCountrySource()
{
    // Arrange
    var expectedOrder = OrderFactory.GetOrderDocument();

    mockOrdersRepository.Setup(x => x.GetOrderByInternalIdCountrySource("id123", "ES"))
                        .Returns(expectedOrder);

    var sut = GetSut();

    // Act
    var result = sut.GetOrderById(true, "id123", "ES");

    // Assert
    result.Should().Be(expectedOrder);
}


[Fact]
public void GetOrderById_WhenOmegaIdIsFalse_CallsGetOrderByPartnerIdCountrySource()
{
    // Arrange
    var expectedOrder = OrderFactory.GetOrderDocument();

    mockOrdersRepository.Setup(x => x.GetOrderByPartnerIdCountrySource("id123", "ES"))
                        .Returns(expectedOrder);

    var sut = GetSut();

    // Act
    var result = sut.GetOrderById(false, "id123", "ES");

    // Assert
    result.Should().Be(expectedOrder);
}

[Fact]
public void GetOrderById_WhenRepositoryThrowsException_LogsAndThrows()
{
    // Arrange
    var ex = new Exception("db error");

    mockOrdersRepository.Setup(x => x.GetOrderByInternalIdCountrySource(It.IsAny<string>(), It.IsAny<string>()))
                        .Throws(ex);

    var sut = GetSut();

    // Act
    Action act = () => sut.GetOrderById(true, "id123", "ES");

    // Assert
    act.Should().Throw<Exception>();

    mockLogger.Verify(x => x.WriteLog(
        "GetOrderById",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("OmegaID") && msg.Contains("id123") && msg.Contains("ES")),
        It.IsAny<string>(),
        It.IsAny<string>()), Times.Once);
}
