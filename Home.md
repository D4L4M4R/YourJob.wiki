[Fact]
public void HandleModifiedFields_ShouldReturnModifiedFields()
{
    // Arrange
    var command = FillOrderPartner();
    var orderService = CreateDefaultServices(mockHandleModifiedFields: false);
    string dummyLog; // solo para la llamada real

    var factoryModifiedFieldsClient = new Mock<IAbstractFactoryModifiedFields>();

    _modifiedFieldsClient
        .Setup(x => x.GetFactory(It.IsAny<string>()))
        .Returns(factoryModifiedFieldsClient.Object);

    factoryModifiedFieldsClient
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
        .Returns(new List<string> { "Var one", "Var two" });

    // Act
    var result = orderService.Object.HandleModifiedFields(
        "ES",
        command,
        true,
        "oldStatus",
        new Dictionary<string, string>(),
        new OrderReturnInfoSQL(),
        out dummyLog);

    // Assert
    result.Should().NotBeNull();
    result.Should().HaveCount(2);
    result.Should().Contain(new[] { "Var one", "Var two" });
}
