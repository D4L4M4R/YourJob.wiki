[Theory]
[MemberData(nameof(GetAllExceptionTestData))]
public async Task Invoke_WithVariousExceptions_ReturnsExpectedStatusAndLogsIfNeeded(
    Exception exception,
    int expectedStatusCode,
    string expectedMessageFragment,
    bool expectLog,
    string? expectedLogFragment = null)
{
    // Arrange
    var context = CreateHttpContext();
    var middleware = new ExceptionHandlerMiddleware(_ => throw exception);

    // Act
    await middleware.Invoke(context, logService.Object);

    // Assert
    context.Response.StatusCode.Should().Be(expectedStatusCode);
    var body = await ReadResponseBody(context);
    body.Should().Contain(expectedMessageFragment);

    if (expectLog)
    {
        logService.Verify(x => x.WriteLog(
            "-",
            Omega.Business.Base.Enums.LogCodes.Error,
            It.Is<string>(msg => msg.Contains(expectedLogFragment)),
            It.IsAny<string>(),
            It.IsAny<string>()), Times.Once);
    }
    else
    {
        logService.Verify(x => x.WriteLog(
            It.IsAny<string>(),
            It.IsAny<Omega.Business.Base.Enums.LogCodes>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>()), Times.Never);
    }
}


public static IEnumerable<object[]> GetAllExceptionTestData()
{
    yield return new object[] { new OrderNotFoundException("not found"), StatusCodes.Status404NotFound, "not found", false, null };
    yield return new object[] { new ExistingMarketplaceOrderIdException("conflict"), StatusCodes.Status409Conflict, "conflict", false, null };
    yield return new object[] { new SubmissionIsCorrectException("submission"), StatusCodes.Status409Conflict, "submission", false, null };
    yield return new object[] { new OmegaAPICommunicationException("omega 409", 409), StatusCodes.Status409Conflict, "omega 409", false, null };
    yield return new object[] { new OmegaAPICommunicationException("omega 500", 500), StatusCodes.Status500InternalServerError, "omega 500", true, "OmegaAPICommunicationException" };
    yield return new object[] { new TaskCanceledException("timeout"), StatusCodes.Status500InternalServerError, "communication problem", true, "TaskCanceledException" };
    yield return new object[] { new Exception("generic error"), StatusCodes.Status500InternalServerError, "generic error", false, null };
}
