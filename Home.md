using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.Hosting;
using Moq;
using Moq.Protected;
using System.Text;
using System.Text.Json;

// ...

[Fact]
public async Task SendImages_WithJpgAndPng_ShouldReturnIds_AndNoErrors()
{
    // TestServer para los GET del ImagesProvider
    var host = await new HostBuilder()
        .ConfigureWebHost(b => b.UseTestServer().Configure(app =>
        {
            app.MapGet("/front.jpg", async ctx =>
            {
                ctx.Response.ContentType = "image/jpeg";
                await ctx.Response.Body.WriteAsync(Encoding.UTF8.GetBytes("jpg-bytes"));
            });
            app.MapGet("/rear.png", async ctx =>
            {
                ctx.Response.ContentType = "image/png";
                await ctx.Response.Body.WriteAsync(Encoding.UTF8.GetBytes("png-bytes"));
            });
        }))
        .StartAsync();
    using var _ = host;

    var baseAddr = host.GetTestServer().BaseAddress.ToString().TrimEnd('/');

    // Mock POST (el HttpClient que pasamos al SUT)
    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r => r.Method == HttpMethod.Post),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new StringContent(JsonSerializer.Serialize(new Image { Id = Guid.NewGuid() }),
                                        Encoding.UTF8, "application/json")
        });

    // Usa tu helper
    var client = CreateHttpClient(handlerMock);

    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client,
        campaignId: "CAMP-1",
        sellerId: "SELL-1",
        listingId: "LIST-1",
        baseUrl: "https://upload.example.com/sellers/{0}/ads/{1}/images",
        imageUris: new[]
        {
            new Uri($"{baseAddr}/front.jpg"),
            new Uri($"{baseAddr}/rear.png")
        });

    ids.Should().HaveCount(2);
    errors.Should().BeEmpty();
}

[Fact]
public async Task SendImages_WithUnsupportedGif_ShouldSkip_AndAddError()
{
    // TestServer para servir el .gif que será descartado por extensión
    var host = await new HostBuilder()
        .ConfigureWebHost(b => b.UseTestServer().Configure(app =>
        {
            app.MapGet("/weird.gif", async ctx =>
            {
                ctx.Response.ContentType = "image/gif";
                await ctx.Response.Body.WriteAsync(Encoding.UTF8.GetBytes("gif-bytes"));
            });
        }))
        .StartAsync();
    using var _ = host;

    var baseAddr = host.GetTestServer().BaseAddress.ToString().TrimEnd('/');

    // Mock POST (no debería ni usarse en este caso, pero lo dejamos Loose)
    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Loose);
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.IsAny<HttpRequestMessage>(),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new StringContent(JsonSerializer.Serialize(new Image { Id = Guid.NewGuid() }),
                                        Encoding.UTF8, "application/json")
        });

    // Usa tu helper
    var client = CreateHttpClient(handlerMock);

    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client,
        campaignId: "CAMP-2",
        sellerId: "SELL-2",
        listingId: "LIST-2",
        baseUrl: "https://upload.example.com/sellers/{0}/ads/{1}/images",
        imageUris: new[]
        {
            new Uri($"{baseAddr}/weird.gif")
        });

    ids.Should().BeEmpty("unsupported extensions are skipped");
    errors.Should().ContainSingle(e => e.Description.Contains(".gif", StringComparison.OrdinalIgnoreCase));
}
