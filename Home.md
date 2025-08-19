using System;
using System.Collections.Generic;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Moq;
using Moq.Protected;
using Xunit;

public class AutoscoutListing
{
    public string Hsn { get; set; }
    public List<Guid> Images { get; set; } = new();
}

// Suponemos que existe tu CommunicationException real.
// Si no, crea un stub mínimo para compilar los tests:
// public class CommunicationException : Exception
// {
//     public HttpStatusCode StatusCode { get; }
//     public string Details { get; }
//     public CommunicationException(HttpStatusCode statusCode, string message, string details = null) : base(message)
//     {
//         StatusCode = statusCode;
//         Details = details;
//     }
// }

public class ImagesService
{
    // Pega aquí el método GetListingImages actualizado
    public async Task<List<Guid>> GetListingImages(HttpClient client, string baseUrl, string listingId, AutoscoutListing requestObject)
    {
        if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
        if (string.IsNullOrEmpty(listingId)) throw new ArgumentNullException(nameof(listingId));
        if (requestObject is null) throw new ArgumentNullException(nameof(requestObject));
        if (client is null) throw new ArgumentNullException(nameof(client));

        var requestUri = $"{baseUrl}/{listingId}";
        HttpResponseMessage httpResponse = null;

        try
        {
            httpResponse = await client.GetAsync(requestUri);
        }
        catch (Exception ex)
        {
            throw new CommunicationException(HttpStatusCode.InternalServerError, $"Error calling {requestUri}", $"Error sending get {requestUri} " + ex.Message);
        }

        if (httpResponse.IsSuccessStatusCode)
        {
            var responseString = await httpResponse.Content.ReadAsStringAsync();

            try
            {
                var autoscoutListing = System.Text.Json.JsonSerializer.Deserialize<AutoscoutListing>(responseString);
                return autoscoutListing?.Images ?? new List<Guid>();
            }
            catch
            {
                throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {requestUri} with campaignId {requestObject?.Hsn}");
            }
        }

        return new List<Guid>();
    }
}

public class ImagesServiceTests
{
    private readonly ImagesService _sut = new ImagesService();

    private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock)
        => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

    [Fact]
    public async Task GetListingImages_ReturnsMappedImages_On200Ok()
    {
        // Arrange
        var baseUrl = "https://api.example.com/listings";
        var listingId = "abc-123";
        var expectedImages = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() };
        var responseObject = new AutoscoutListing { Images = expectedImages };
        var json = JsonSerializer.Serialize(responseObject);

        var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
        handlerMock
            .Protected()
            .Setup<Task<HttpResponseMessage>>(
                "SendAsync",
                ItExpr.Is<HttpRequestMessage>(req =>
                    req.Method == HttpMethod.Get &&
                    req.RequestUri!.ToString() == $"{baseUrl}/{listingId}"),
                ItExpr.IsAny<CancellationToken>())
            .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(json, Encoding.UTF8, "application/json")
            })
            .Verifiable();

        var client = CreateHttpClient(handlerMock);

        // Act
        var result = await _sut.GetListingImages(client, baseUrl, listingId, new AutoscoutListing { Hsn = "HSN-001" });

        // Assert
        Assert.NotNull(result);
        Assert.Equal(expectedImages.Count, result.Count);
        Assert.Equal(expectedImages, result);

        handlerMock.Protected().Verify(
            "SendAsync",
            Times.Once(),
            ItExpr.IsAny<HttpRequestMessage>(),
            ItExpr.IsAny<CancellationToken>());
    }

    [Fact]
    public async Task GetListingImages_ReturnsEmptyList_OnNonSuccess()
    {
        // Arrange
        var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
        handlerMock
            .Protected()
            .Setup<Task<HttpResponseMessage>>(
                "SendAsync",
                ItExpr.IsAny<HttpRequestMessage>(),
                ItExpr.IsAny<CancellationToken>())
            .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.BadRequest)
            {
                Content = new StringContent("{\"error\":\"bad request\"}", Encoding.UTF8, "application/json")
            });

        var client = CreateHttpClient(handlerMock);

        // Act
        var result = await _sut.GetListingImages(client, "https://api.example.com/listings", "abc", new AutoscoutListing());

        // Assert
        Assert.NotNull(result);
        Assert.Empty(result);
    }

    [Fact]
    public async Task GetListingImages_ThrowsCommunicationException_OnInvalidJson()
    {
        // Arrange: 200 OK con JSON no compatible con AutoscoutListing
        var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
        handlerMock
            .Protected()
            .Setup<Task<HttpResponseMessage>>("SendAsync",
                ItExpr.IsAny<HttpRequestMessage>(),
                ItExpr.IsAny<CancellationToken>())
            .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent("{\"images\":\"no-es-una-lista\"}", Encoding.UTF8, "application/json")
            });

        var client = CreateHttpClient(handlerMock);

        // Act + Assert
        var ex = await Assert.ThrowsAsync<CommunicationException>(() =>
            _sut.GetListingImages(client, "https://api.example.com/listings", "abc", new AutoscoutListing { Hsn = "HSN-X" })
        );

        Assert.Equal(HttpStatusCode.OK, ex.StatusCode);
        Assert.Contains("HSN-X", ex.Details ?? string.Empty);
    }

    [Fact]
    public async Task GetListingImages_ThrowsCommunicationException_OnTransportError()
    {
        // Arrange: simulamos una excepción de transporte
        var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
        handlerMock
            .Protected()
            .Setup<Task<HttpResponseMessage>>("SendAsync",
                ItExpr.IsAny<HttpRequestMessage>(),
                ItExpr.IsAny<CancellationToken>())
            .ThrowsAsync(new InvalidOperationException("boom"));

        var client = CreateHttpClient(handlerMock);

        // Act + Assert
        var ex = await Assert.ThrowsAsync<CommunicationException>(() =>
            _sut.GetListingImages(client, "https://api.example.com/listings", "abc", new AutoscoutListing { Hsn = "HSN-Y" })
        );

        Assert.Equal(HttpStatusCode.InternalServerError, ex.StatusCode);
        Assert.Contains("Error sending get", ex.Message);
    }

    [Fact]
    public async Task GetListingImages_Throws_OnNullClient()
    {
        await Assert.ThrowsAsync<ArgumentNullException>(() =>
            _sut.GetListingImages(null, "u", "id", new AutoscoutListing()));
    }

    [Theory]
    [InlineData(null, "abc", "hsn", "baseUrl")]
    [InlineData("", "abc", "hsn", "baseUrl")]
    [InlineData("https://api.example.com/listings", null, "hsn", "listingId")]
    [InlineData("https://api.example.com/listings", "", "hsn", "listingId")]
    public async Task GetListingImages_Throws_OnArgNullOrEmpty(string baseUrl, string listingId, string hsn, string paramName)
    {
        var client = CreateHttpClient(new Mock<HttpMessageHandler>(MockBehavior.Loose));
        var req = new AutoscoutListing { Hsn = hsn };

        var ex = await Assert.ThrowsAsync<ArgumentNullException>(() =>
            _sut.GetListingImages(client, baseUrl, listingId, req));

        Assert.Equal(paramName, ex.ParamName);
    }

    [Fact]
    public async Task GetListingImages_Throws_OnNullRequestObject()
    {
        var client = CreateHttpClient(new Mock<HttpMessageHandler>(MockBehavior.Loose));
        await Assert.ThrowsAsync<ArgumentNullException>(() =>
            _sut.GetListingImages(client, "https://api.example.com/listings", "abc", null));
    }
}
