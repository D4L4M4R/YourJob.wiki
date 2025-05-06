[Fact]
public void GetCloseOperationInfoList_ReturnsPagedResult()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IOperationErrorRepository>();
    var mockOptions = Options.Create(new ServiceSettings());

    int totalCountOut;
    var expectedPagedResult = new Omega.Business.PagedResult<OperationErrorDocument>
    {
        Items = new[]
        {
            new OperationErrorDocument { Id = "op1" },
            new OperationErrorDocument { Id = "op2" }
        }
    };

    mockRepo.Setup(r => r.GetOperationErrorListByStatus(true, 1, 10, out It.Ref<int>.IsAny))
            .Returns((bool solved, int page, int size, out int count) =>
            {
                count = 2;
                return expectedPagedResult;
            });

    var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

    // Act
    var result = sut.GetCloseOperationInfoList(true, 10, 1, out totalCountOut);

    // Assert
    result.Should().Be(expectedPagedResult);
    totalCountOut.Should().Be(2);
}

[Fact]
public void GetCloseOperationInfoList_WhenExceptionThrown_LogsAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IOperationErrorRepository>();
    var mockOptions = Options.Create(new ServiceSettings());

    var exception = new Exception("Something went wrong");

    mockRepo.Setup(r => r.GetOperationErrorListByStatus(false, 5, 2, out It.Ref<int>.IsAny))
            .Throws(exception);

    var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

    // Act
    int totalCountOut;
    var act = () => sut.GetCloseOperationInfoList(false, 5, 2, out totalCountOut);

    // Assert
    act.Should().Throw<Exception>().WithMessage("Something went wrong");

    mockLogger.Verify(x => x.WriteLog(
        "ListCloseOperationInfo",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error Getting all the closing operation info in Cosmos")),
        It.Is<string>(msg => msg.Contains("Something went wrong"))
    ), Times.Once);
}
