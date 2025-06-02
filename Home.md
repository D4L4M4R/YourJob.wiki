[Fact]
public void HandleModifiedFields_ShouldUpdateFields()
{
    // Arrange
    var command = FillOrderPartner();
    var orderService = CreateDefaultServices(mockHandleModifiedFields: false);

    var factoryMock = new Mock<IAbstractFactoryModifiedFields>();
    _modifiedFieldsClient
        .Setup(x => x.GetFactory(It.IsAny<string>()))
        .Returns(factoryMock.Object);

    string expectedLog = "Expected log";

    factoryMock
        .Setup(x => x.CreateModifiedFields(
            It.IsAny<string>(),
            out It.Ref<string>.IsAny,
            It.IsAny<Dictionary<string, string>>(),
            It.IsAny<string>(),
            It.IsAny<OrderReturnInfoSQL>(),
            It.IsAny<string>(),
            It.IsAny<int>(),
            It.IsAny<double>(),
            It.IsAny<string>(),
            It.IsAny<ReturnInfoOrderCountryPatch>()))
        .Callback((string country,
                   out string textToLog,
                   Dictionary<string, string> dict,
                   string status,
                   OrderReturnInfoSQL returnInfo,
                   string insuranceRef,
                   int term,
                   double fee,
                   string orderStatus,
                   ReturnInfoOrderCountryPatch returnPatch) =>
        {
            textToLog = expectedLog; // Este valor será asignado correctamente
        })
        .Returns(new List<string>());

    // Act
    string actualLog;
    orderService.Object.HandleModifiedFields(
        "ES", command, true, "oldStatus",
        new Dictionary<string, string>(),
        new OrderReturnInfoSQL(),
        out actualLog
    );

    // Assert
    actualLog.Should().Be(expectedLog);
}
