No entiendo este test:

[Fact]
public async Task SendImages_WithMixedJpgAndGif_ShouldReturnOneId_AndOneError()
{
    // arrange
    var sellerId = "SELL-3";
    var listingId = "LIST-3";
    var campaignId = "CAMP-3";
    var uploadUrl = "https://api.example.com";
    //var uploadUrlFinal = $"https://upload.example.com/sellers/{sellerId}/ads/{listingId}/images";

    var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // GET valids
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get && r.RequestUri!.AbsolutePath.EndsWith("/front.jpg")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent([1, 2, 3])
        });

    // GET gif (not supported)
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Get && r.RequestUri!.AbsolutePath.EndsWith("/weird.gif")),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new ByteArrayContent([7, 7, 7])
        });

    // jpg
    handlerMock.Protected()
        .Setup<Task<HttpResponseMessage>>("SendAsync",
            ItExpr.Is<HttpRequestMessage>(r =>
                r.Method == HttpMethod.Post && r.RequestUri!.ToString() == uploadUrl),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(() =>
        {
            var payload = JsonSerializer.Serialize(new Image { Id = Guid.NewGuid() });
            return new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(payload, Encoding.UTF8, "application/json")
            };
        });

    var client = CreateHttpClient(handlerMock);
    var sut = new ImagesService();

    var (ids, errors) = await sut.SendImages(
        client, campaignId, sellerId, listingId, uploadUrl,
        [
            new Uri("http://localhost/front.jpg"),
            new Uri("http://localhost/weird.gif")
        ]);

    // assert
    ids.Should().HaveCount(1, "only the jpg should be uploaded");
    errors.Should().HaveCount(1, "one unsupported extension should be reported");
}

Por qué sobreescribes tres veces el handlerMock?
Además, el test me está dando error "System.NullReferenceException : Object reference not set to an instance of an object." al llamar a 
await sut.SendImages
y donde está fallando es en ImagesService en la línea
var imageResponse = await client.PostAsync(requestUri, imageContent);

Además el ImagesProvider lo tengo así:

using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net.Http;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ImagesProvider : IDisposable
    {
        private readonly HttpClient _httpClient;
        private readonly List<Stream> _imageStreams;
        private readonly bool _ownsClient;
        private bool _disposed;

        public ImagesProvider()
        {
            _httpClient = new HttpClient();
            _imageStreams = new List<Stream>();
            _ownsClient = true;
        }
        public ImagesProvider(HttpClient httpClient)
        {
            _httpClient = httpClient ?? throw new ArgumentNullException(nameof(httpClient));
            _ownsClient = false;
        }

        public async IAsyncEnumerable<(Stream data, string fileName)> ConvertUrisToStream(IEnumerable<Uri> imageUris)
        {
            ObjectDisposedException.ThrowIf(_disposed, this);

            if (imageUris?.Count() > 0)
            {
                foreach (var uri in imageUris)
                {
                    var stream = await _httpClient.GetStreamAsync(uri);
                    var fileName = Path.GetFileName(uri.LocalPath);
                    yield return (stream, fileName);
                }
            }
        }
        public void Dispose()
        {
            if (_disposed) return;
            foreach (var s in _imageStreams)
            {
                s.Dispose();
            }
            if (_ownsClient) _httpClient.Dispose();
            _disposed = true;
        }
    }
}
