[Fact]
public async Task SendImages_WithMixedJpgAndGif_ShouldReturnOneId_AndOneError()
{
    // arrange
    var sellerId   = "SELL-3";
    var listingId  = "LIST-3";
    var campaignId = "CAMP-3";

    // Usa el mismo patrón que producción: placeholders {0} y {1}
    var uploadUrl      = "https://upload.example.com/sellers/{0}/ads/{1}/images";
    var uploadUrlFinal = $"https://upload.example.com/sellers/{sellerId}/ads/{listingId}/images";

    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // GET válido (front.jpg)
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get &&
                r.RequestUri != null &&
                r.RequestUri.AbsolutePath.EndsWith("/front.jpg")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 1, 2, 3 })
        });

    // GET no soportado (weird.gif) -> el provider lo descarga, pero tu método lo saltará por extensión
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get &&
                r.RequestUri != null &&
                r.RequestUri.AbsolutePath.EndsWith("/weird.gif")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 7, 7, 7 })
        });

    // POST para el jpg: match con la URL FINAL ya formateada
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Post &&
                r.RequestUri != null &&
                r.RequestUri.ToString() == uploadUrlFinal),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(() =>
        {
            var payload = System.Text.Json.JsonSerializer.Serialize(new Image { Id = Guid.NewGuid() });
            return new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(payload, Encoding.UTF8, "application/json")
            };
        });

    var client = CreateHttpClient(handlerMock);
    var sut    = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client, campaignId, sellerId, listingId, uploadUrl,
        new[]
        {
            new Uri("http://localhost/front.jpg"),
            new Uri("http://localhost/weird.gif")
        });

    // assert
    ids.Should().HaveCount(1, "only the jpg should be uploaded");
    errors.Should().HaveCount(1, "one unsupported extension should be reported (.gif)");

    // opcional: verifica que hubo exactamente 1 POST
    handlerMock.Protected().Verify(
        "SendAsync",
        Times.Once(),
        ItExpr.Is<HttpRequestMessage>(r => r.Method == HttpMethod.Post),
        ItExpr.IsAny<CancellationToken>());
}
