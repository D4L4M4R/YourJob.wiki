[Fact]
public async Task Invoke_WithOrderNotFoundException_ReturnsNotFound()
{
    // Arrange
    var context = CreateHttpContext();

    var exception = new OrderNotFoundException("order not found");
    var requestDelegate = new RequestDelegate(_ => throw exception);

    var middleware = new ExceptionHandlerMiddleware(requestDelegate);

    // Act
    await middleware.Invoke(context, logService.Object);

    // Assert
    context.Response.StatusCode.Should().Be(StatusCodes.Status404NotFound);
    var body = await ReadResponseBody(context);
    body.Should().Be("order not found");

    logService.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
}
