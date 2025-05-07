[Fact]
public async Task ChangeMarketplaceId_WhenCalled_UpdatesSuccessfully()
{
    // Arrange
    string omegaId = "omega123";
    string mkId = "newMkId";

    // Simula que la actualización se completa sin error.
    mockOrdersRepository.Setup(x => x.UpdateOrderMarketplaceId(omegaId, mkId))
                        .Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.ChangeMarketplaceId(omegaId, mkId);

    // Assert
    await act.Should().NotThrowAsync();
}

[Fact]
public async Task ChangeMarketplaceId_WhenOrderNotFoundException_LogsAndThrows()
{
    // Arrange
    string omegaId = "omega123";
    string mkId = "newMkId";
    var ex = new OrderNotFoundException("Order not found");

    mockOrdersRepository.Setup(x => x.UpdateOrderMarketplaceId(omegaId, mkId))
                        .ThrowsAsync(ex);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.ChangeMarketplaceId(omegaId, mkId);

    // Assert
    await act.Should().ThrowAsync<OrderNotFoundException>();

    mockLogger.Verify(x => x.WriteLog(
        "",
        LogCodes.Error,
        It.IsAny<string>(),
        It.Is<string>(msg => msg.Contains("Order not found")),
        It.IsAny<string>()), Times.Once);
}

[Fact]
public async Task ChangeMarketplaceId_WhenExistingMarketplaceOrderIdException_LogsAndThrows()
{
    // Arrange
    string omegaId = "omega123";
    string mkId = "newMkId";
    var ex = new ExistingMarketplaceOrderIdException("Marketplace order id already exists");

    mockOrdersRepository.Setup(x => x.UpdateOrderMarketplaceId(omegaId, mkId))
                        .ThrowsAsync(ex);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.ChangeMarketplaceId(omegaId, mkId);

    // Assert
    await act.Should().ThrowAsync<ExistingMarketplaceOrderIdException>();

    mockLogger.Verify(x => x.WriteLog(
        "",
        LogCodes.Error,
        It.IsAny<string>(),
        It.Is<string>(msg => msg.Contains("Marketplace order id already exists")),
        It.IsAny<string>()), Times.Once);
}

[Fact]
public async Task ChangeMarketplaceId_WhenGenericException_LogsAndThrows()
{
    // Arrange
    string omegaId = "omega123";
    string mkId = "newMkId";
    var ex = new Exception("generic error");

    mockOrdersRepository.Setup(x => x.UpdateOrderMarketplaceId(omegaId, mkId))
                        .ThrowsAsync(ex);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.ChangeMarketplaceId(omegaId, mkId);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("generic error");

    mockLogger.Verify(x => x.WriteLog(
        "",
        LogCodes.Error,
        It.IsAny<string>(),
        It.Is<string>(msg => msg.Contains("generic error")),
        It.IsAny<string>()), Times.Once);
}
