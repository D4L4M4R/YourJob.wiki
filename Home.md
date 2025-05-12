[Fact]
public void CurrentToken_ShouldReturnExistingToken_IfNotExpired()
{
    // Arrange
    var mockOptions = new Mock<IOptions<ISSettings>>();
    mockOptions.Setup(o => o.Value).Returns(new ISSettings
    {
        client_id = "test-client",
        client_secret = "secret",
        grant_type = "client_credentials",
        scope = "api",
        uri = "http://localhost/token"
    });

    var mockHttpClientFactory = new Mock<IHttpClientFactory>();

    var handler = new TestableAuthenticationDelegatingHandler(mockOptions.Object, mockHttpClientFactory.Object);

    var expectedToken = "abc123";
    handler.SetToken(new Token
    {
        access_token = expectedToken,
        expire_time = DateTime.UtcNow.AddMinutes(10) // No expirado
    });

    // Act
    var token = handler.CurrentToken();

    // Assert
    token.Should().Be(expectedToken);
}
