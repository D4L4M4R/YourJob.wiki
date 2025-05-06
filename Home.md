[Fact]
public async Task GetCloseOperationInfoById_ReturnsOperation()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IOperationErrorRepository>();
    var mockOptions = Options.Create(new ServiceSettings());

    var expected = new OperationErrorDocument { Id = "op123" };

    mockRepo.Setup(r => r.Get("op123", "partition"))
            .ReturnsAsync(expected);

    var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

    // Act
    var result = await sut.GetCloseOperationInfoById("op123", "partition");

    // Assert
    result.Should().Be(expected);
}

[Fact]
public async Task GetCloseOperationInfoById_WhenNotFound_ReturnsNull()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IOperationErrorRepository>();
    var mockOptions = Options.Create(new ServiceSettings());

    var notFoundException = new CosmosException("Not found", System.Net.HttpStatusCode.NotFound, 0, "", 0);

    mockRepo.Setup(r => r.Get("op123", "partition"))
            .ThrowsAsync(notFoundException);

    var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

    // Act
    var result = await sut.GetCloseOperationInfoById("op123", "partition");

    // Assert
    result.Should().BeNull();
}

[Fact]
public async Task GetCloseOperationInfoById_WhenCosmosExceptionNotNotFound_LogsAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IOperationErrorRepository>();
    var mockOptions = Options.Create(new ServiceSettings());

    var cosmosEx = new CosmosException("Internal error", System.Net.HttpStatusCode.InternalServerError, 0, "", 0);

    mockRepo.Setup(r => r.Get("op123", "partition")).ThrowsAsync(cosmosEx);

    var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

    // Act
    var act = async () => await sut.GetCloseOperationInfoById("op123", "partition");

    // Assert
    await act.Should().ThrowAsync<CosmosException>().WithMessage("Internal error");

    mockLogger.Verify(x => x.WriteLog(
        "GetCloseOperationInfoById",
        LogCodes.SubmitCampaignCloseOperationFeeds,
        It.Is<string>(msg => msg.Contains("Error Getting closing operation info by Id")),
        It.Is<string>(msg => msg.Contains("Internal error"))
    ), Times.Once);
}

[Fact]
public async Task GetCloseOperationInfoById_WhenGeneralException_LogsAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IOperationErrorRepository>();
    var mockOptions = Options.Create(new ServiceSettings());

    var ex = new Exception("Unexpected error");

    mockRepo.Setup(r => r.Get("op123", "partition")).ThrowsAsync(ex);

    var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

    // Act
    var act = async () => await sut.GetCloseOperationInfoById("op123", "partition");

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("Unexpected error");

    mockLogger.Verify(x => x.WriteLog(
        "GetCloseOperationInfoById",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error Getting closing operation info by Id")),
        It.Is<string>(msg => msg.Contains("Unexpected error"))
    ), Times.Once);
}
