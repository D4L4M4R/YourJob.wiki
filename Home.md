[Fact]
public async Task DoPatchCall_WhenSuccessResponse_ShouldReturnTrue()
{
    // arrange
    var baseUrl  = "https://api.example.com";     // RequestUrl
    var sellerId = "SELLER_1";
    var listingId = "LIST_99";
    var images = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() };

    // Mock handler → devuelve 200 OK para el PATCH a la URL esperada
    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>(
            "SendAsync",
            ItExpr.Is<HttpRequestMessage>(req =>
                req.Method == HttpMethod.Patch &&
                req.RequestUri!.ToString() == $"{baseUrl}/customers/{sellerId}/listings/{listingId}"),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK))
        .Verifiable();

    // HttpClient mockeado que usará el SUT
    var client = new HttpClient(handlerMock.Object);

    var settings    = new AutoscoutSettings { SellerId = sellerId };
    var urlSettings = new UrlSettings();

    var sut = new Mock<AutoscoutSubmitImages>(baseUrl, client, settings, urlSettings, TestHelper.GetMappingDictionary())
    { CallBase = true };

    // Asegura que RequestUrl = _url
    sut.Object.SetComponentSettings();

    // Evita JsonContent.Create(null): inicializa RequestObject por reflexión
    sut.Object.GetType()
        .GetProperty("RequestObject", System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic)
        ?.SetValue(sut.Object, new AutoscoutListing());

    // act
    var result = await sut.Object.DoPatchCall(images, listingId);

    // assert
    result.Should().BeTrue();
    handlerMock.Protected().Verify(
        "SendAsync",
        Times.Once(),
        ItExpr.IsAny<HttpRequestMessage>(),
        ItExpr.IsAny<CancellationToken>());
}
