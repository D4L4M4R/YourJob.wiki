[Fact]
public async Task SendImages_WithJpgAndPng_ShouldReturnIds_AndNoErrors()
{
    // arrange
    var sellerId = "SELL-1";
    var listingId = "LIST-1";
    var campaignId = "CAMP-1";
    var uploadUrl = "https://upload.example.com/sellers/{0}/ads/{1}/images";
    var uploadUrlFinal = $"https://upload.example.com/sellers/{sellerId}/ads/{listingId}/images";

    // Mock handler que sirve GET de imágenes y POST de subida
    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // GET /front.jpg
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get &&
                r.RequestUri!.AbsolutePath.EndsWith("/front.jpg")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 1, 2, 3 })
            { Headers = { ContentType = new System.Net.Http.Headers.MediaTypeHeaderValue("image/jpeg") } }
        });

    // GET /rear.png
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get &&
                r.RequestUri!.AbsolutePath.EndsWith("/rear.png")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 4, 5, 6 })
            { Headers = { ContentType = new System.Net.Http.Headers.MediaTypeHeaderValue("image/png") } }
        });

    // POST upload (se llamará dos veces; devolvemos OK siempre con un id)
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Post &&
                r.RequestUri!.ToString() == uploadUrlFinal),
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
    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client,
        campaignId,
        sellerId,
        listingId,
        uploadUrl,
        new[]
        {
            new Uri("http://localhost/front.jpg"),
            new Uri("http://localhost/rear.png"),
        });

    // assert
    ids.Should().HaveCount(2, "both jpg and png are supported");
    errors.Should().BeEmpty("no errors expected for supported types and 200 responses");

    handlerMock.Protected().Verify(
        "SendAsync",
        Times.Exactly(2),
        ItExpr.Is<HttpRequestMessage>(r => r.Method == HttpMethod.Post && r.RequestUri!.ToString() == uploadUrlFinal),
        ItExpr.IsAny<CancellationToken>());
}

[Fact]
public async Task SendImages_WithUnsupportedGif_ShouldSkipAndAddError_AndNotPost()
{
    // arrange
    var sellerId = "SELL-2";
    var listingId = "LIST-2";
    var campaignId = "CAMP-2";
    var uploadUrl = "https://upload.example.com/sellers/{0}/ads/{1}/images";
    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // GET /weird.gif (el provider lo descargará, pero tu código lo saltará por extensión)
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get &&
                r.RequestUri!.AbsolutePath.EndsWith("/weird.gif")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 9, 9, 9 })
            { Headers = { ContentType = new System.Net.Http.Headers.MediaTypeHeaderValue("image/gif") } }
        });

    var client = CreateHttpClient(handlerMock);
    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client,
        campaignId,
        sellerId,
        listingId,
        uploadUrl,
        new[] { new Uri("http://localhost/weird.gif") });

    // assert
    ids.Should().BeEmpty("gif must be skipped");
    errors.Should().ContainSingle(e => e.Description.Contains(".gif", StringComparison.OrdinalIgnoreCase) ||
                                       e.Description.Contains("gif", StringComparison.OrdinalIgnoreCase));

    // Verifica que NO hubo POST
    handlerMock.Protected().Verify(
        "SendAsync",
        Times.Never(),
        ItExpr.Is<HttpRequestMessage>(r => r.Method == HttpMethod.Post),
        ItExpr.IsAny<CancellationToken>());
}

[Fact]
public async Task SendImages_WithMixedJpgAndGif_ShouldReturnOneId_AndOneError()
{
    // arrange
    var sellerId = "SELL-3";
    var listingId = "LIST-3";
    var campaignId = "CAMP-3";
    var uploadUrl = "https://upload.example.com/sellers/{0}/ads/{1}/images";
    var uploadUrlFinal = $"https://upload.example.com/sellers/{sellerId}/ads/{listingId}/images";

    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // GET válidos
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get && r.RequestUri!.AbsolutePath.EndsWith("/front.jpg")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 1, 2, 3 })
        });

    // GET gif (no soportado)
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get && r.RequestUri!.AbsolutePath.EndsWith("/weird.gif")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent(new byte[] { 7, 7, 7 })
        });

    // POST para el jpg
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Post && r.RequestUri!.ToString() == uploadUrlFinal),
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
    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client, campaignId, sellerId, listingId, uploadUrl,
        new[]
        {
            new Uri("http://localhost/front.jpg"),
            new Uri("http://localhost/weird.gif")
        });

    // assert
    ids.Should().HaveCount(1, "only the jpg should be uploaded");
    errors.Should().HaveCount(1, "one unsupported extension should be reported");
}

[Fact]
public async Task SendImages_WhenEmptyInput_ShouldReturnEmptyLists()
{
    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Loose);
    var client = CreateHttpClient(handlerMock);
    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client, "CAMP-0", "SELL-0", "LIST-0",
        "https://upload.example.com/sellers/{0}/ads/{1}/images",
        Array.Empty<Uri>());

    ids.Should().BeEmpty();
    errors.Should().BeEmpty();

    // Y no debería haber POST ni GET
    handlerMock.Protected().Verify(
        "SendAsync", Times.Never(),
        ItExpr.IsAny<HttpRequestMessage>(), ItExpr.IsAny<CancellationToken>());
}
