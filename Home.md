[Fact]
public void CurrentToken_ShouldRequestNewToken_WhenTokenIsNullOrExpired()
{
    // Arrange
    var expectedToken = "new-access-token";

    var mockOptions = new Mock<IOptions<ISSettings>>();
    mockOptions.Setup(o => o.Value).Returns(new ISSettings
    {
        client_id = "client",
        client_secret = "secret",
        grant_type = "client_credentials",
        scope = "scope",
        uri = "http://localhost/token"
    });

    var fakeResponse = new HttpResponseMessage(System.Net.HttpStatusCode.OK)
    {
        Content = new StringContent($@"{{ ""access_token"": ""{expectedToken}"", ""expires_in"": ""3600"" }}")
    };

    var handlerMock = new Mock<HttpMessageHandler>();
    handlerMock
        .Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.IsAny<HttpRequestMessage>(),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(fakeResponse);

    var httpClient = new HttpClient(handlerMock.Object);

    var httpClientFactory = new Mock<IHttpClientFactory>();

    // 👇 CORRECCIÓN IMPORTANTE: usa el nombre exacto que se espera
    httpClientFactory
        .Setup(f => f.CreateClient(InfrastructureConstants.OmegaSimplyClientGetToken))
        .Returns(httpClient);

    var handler = new AuthenticationDelegatingHandler(mockOptions.Object, httpClientFactory.Object)
    {
        token = null // fuerza que se ejecute DoAccess
    };

    // Act
    var result = handler.CurrentToken();

    // Assert
    result.Should().Be(expectedToken);
}
