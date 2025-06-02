[Fact]
public void HandleModifiedFields_ShouldUpdateFields()
{
    // Arrange
    var command = FillOrderPartner();
    var orderService = CreateDefaultServices(mockHandleModifiedFields: false);

    string expectedLog = "Expected log";
    string actualLog;

    var factoryModifiedFieldsClient = new Mock<IAbstractFactoryModifiedFields>();

    _modifiedFieldsClient
        .Setup(x => x.GetFactory(It.IsAny<string>()))
        .Returns(factoryModifiedFieldsClient.Object);

    // Setup del método con out parameter correctamente
    factoryModifiedFieldsClient
        .Setup(x => x.CreateModifiedFields(
            It.IsAny<string>(),
            out expectedLog,
            It.IsAny<Dictionary<string, string>>(),
            It.IsAny<string>(),
            It.IsAny<OrderReturnInfoSQL>(),
            It.IsAny<string>(),
            It.IsAny<int>(),
            It.IsAny<double>(),
            It.IsAny<string>(),
            It.IsAny<ReturnInfoOrderCountryPatch>()))
        .Returns(new List<string>());

    // Act
    orderService.Object.HandleModifiedFields(It.IsAny<string>(), command, true, It.IsAny<string>(), It.IsAny<Dictionary<string, string>>(), It.IsAny<OrderReturnInfoSQL>(), out actualLog);

    // Assert
    actualLog.Should().Be(expectedLog);
}
