[Fact]
public async Task Invoke_WithOmegaAPICommunicationException_NotConflict_Returns500AndLogs()
{
    // Arrange
    var context = CreateHttpContext();

    var exception = new OmegaAPICommunicationException("omega error", 500);
    var requestDelegate = new RequestDelegate(_ => throw exception);

    var middleware = new ExceptionHandlerMiddleware(requestDelegate);

    // Act
    await middleware.Invoke(context, logService.Object);

    // Assert
    context.Response.StatusCode.Should().Be(StatusCodes.Status500InternalServerError);
    var body = await ReadResponseBody(context);
    body.Should().Be("omega error");

    logService.Verify(x => x.WriteLog(
        "-",
        Omega.Business.Base.Enums.LogCodes.Error,
        It.Is<string>(msg => msg.Contains("OmegaAPICommunicationException")),
        It.IsAny<string>()), Times.Once);
}
