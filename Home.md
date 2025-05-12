[Fact]
public void CurrentToken_ShouldReturnExistingToken_IfNotExpired()
{
    // Arrange
    var mockOptions = new Mock<IOptions<ISSettings>>();
    mockOptions.Setup(o => o.Value).Returns(new ISSettings
    {
        client_id = "client",
        client_secret = "secret",
        grant_type = "client_credentials",
        scope = "scope",
        uri = "http://localhost/token"
    });

    var mockHttpClientFactory = new Mock<IHttpClientFactory>();

    var handler = new AuthenticationDelegatingHandler(mockOptions.Object, mockHttpClientFactory.Object)
    {
        token = new Token
        {
            access_token = "token-123",
            expire_time = DateTime.UtcNow.AddMinutes(10) // no expirado
        }
    };

    // Act
    var result = handler.CurrentToken();

    // Assert
    result.Should().Be("token-123");
}
