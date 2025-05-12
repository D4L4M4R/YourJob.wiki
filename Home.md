[Fact]
public async Task Invoke_WithTaskCanceledException_Returns500AndLogs()
{
    // Arrange
    var context = CreateHttpContext();

    var exception = new TaskCanceledException("timeout");
    var requestDelegate = new RequestDelegate(_ => throw exception);

    var middleware = new ExceptionHandlerMiddleware(requestDelegate);

    // Act
    await middleware.Invoke(context, logService.Object);

    // Assert
    context.Response.StatusCode.Should().Be(StatusCodes.Status500InternalServerError);
    var body = await ReadResponseBody(context);
    body.Should().Contain("communication problem");

    logService.Verify(x => x.WriteLog(
        "-",
        Omega.Business.Base.Enums.LogCodes.Error,
        It.Is<string>(msg => msg.Contains("TaskCanceledException")),
        It.IsAny<string>()), Times.Once);
}
