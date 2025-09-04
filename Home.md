[Fact]
public async Task GetModels_WhenCached_ShouldSkipHttpCall_OnSecondInvocation()
{
    // arrange
    var baseUrl = "https://api.example.com/makes";
    var makeId = "42";
    var expectedUrl = $"{baseUrl}?makeId={makeId}";

    var payload = new MakeContainer
    {
        Makes =
        [
            new Make
            {
                Id = int.Parse(makeId),
                Name = "Lancia",
                Models = TestHelper.FillModels()
            }
        ]
    };
    var json = JsonSerializer.Serialize(payload);

    var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // Solo permitimos UNA llamada HTTP GET (la 1ª). Si hubiera una 2ª, el test fallará.
    handler.Protected()
        .Setup<Task<HttpResponseMessage>>(
            "SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get &&
                r.RequestUri!.ToString() == expectedUrl),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new StringContent(json, Encoding.UTF8, "application/json")
        })
        .Verifiable();

    var client = CreateHttpClient(handler);
    var sut = new ModelsService();

    // act
    var (firstMakes, firstErrors)  = await sut.GetModels(client, baseUrl, makeId);
    var (secondMakes, secondErrors) = await sut.GetModels(client, baseUrl, makeId); // debe venir de caché

    // assert
    firstErrors.Should().BeEmpty();
    secondErrors.Should().BeEmpty();

    firstMakes.Should().NotBeNullOrEmpty();
    secondMakes.Should().NotBeNullOrEmpty();
    secondMakes.Should().BeEquivalentTo(firstMakes, "second call should be served from cache");

    // comprobamos que SOLO hubo una llamada HTTP
    handler.Protected().Verify(
        "SendAsync",
        Times.Once(),
        ItExpr.IsAny<HttpRequestMessage>(),
        ItExpr.IsAny<CancellationToken>());
}
