Vale, al final la clase ha quedado así:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http.Headers;
using System.Net.Http;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using System.IO;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ImagesService : IImagesService
    {
        public async Task<(List<Guid>, List<PartnerCommunicator.Abstractions.Models.Error>)> GetListingImages(HttpClient client, string baseUrl, string listingId, AutoscoutListing requestObject)
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (string.IsNullOrEmpty(listingId)) throw new ArgumentNullException(nameof(listingId));
            if (requestObject is null) throw new ArgumentNullException(nameof(requestObject));
            if (client is null) throw new ArgumentNullException(nameof(client));

            List<PartnerCommunicator.Abstractions.Models.Error> errors = new();

            var requestUri = $"{baseUrl}/{listingId}";
            HttpResponseMessage httpResponse = null;
            try
            {
                httpResponse = await client.GetAsync(requestUri);
            }
            catch (Exception ex)
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = ex.Message,
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });

                return ([], errors);
            }

            if (httpResponse.IsSuccessStatusCode)
            {
                var responseString = await httpResponse.Content.ReadAsStringAsync();

                AutoscoutListing autoscoutListing = new();

                try
                {
                    autoscoutListing = System.Text.Json.JsonSerializer.Deserialize<AutoscoutListing>(responseString);
                }
                catch (Exception ex)
                {
                    errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                    {
                        Description = ex.Message,
                        ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                    });
                }

                return (autoscoutListing?.Images ?? [], errors);
            }
            else
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = httpResponse.StatusCode.ToString(),
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });
            }

            return ([], errors);
        }

        public async Task<(List<Guid>, List<PartnerCommunicator.Abstractions.Models.Error>)> SendImages(HttpClient client, string campaignId, string sellerId, string listingId, string baseUrl, IEnumerable<Uri> imageUris)
        {
            List<Guid> imagesIds = new ();
            List<PartnerCommunicator.Abstractions.Models.Error> errors = new();

            ArgumentNullException.ThrowIfNull(client);

            if (imageUris?.Count() == 0)
            {
                return ([], []);
            }

            if (string.IsNullOrWhiteSpace(campaignId))
            {
                throw new ArgumentException($"'{nameof(campaignId)}' cannot be null or whitespace.", nameof(campaignId));
            }

            if (string.IsNullOrWhiteSpace(sellerId))
            {
                throw new ArgumentException($"'{nameof(sellerId)}' cannot be null or whitespace.", nameof(sellerId));
            }
            client.DefaultRequestHeaders.Add("X-Autoscout-Insertion-Request-Id", campaignId);

            using var provider = new ImagesProvider();
            var data = provider.ConvertUrisToStream(imageUris);

            await foreach (var d in data)
            {
                // Detect file extension
                var ext = Path.GetExtension(d.fileName)?.ToLowerInvariant();
                string contentType = ext switch
                {
                    ".jpg" or ".jpeg" => "image/jpeg",
                    ".png" => "image/png",
                    _ => null
                };

                if (contentType is null)
                {
                    errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                    {
                        Description = $"Image extension {ext} not suported for file {d.fileName}",
                        ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                    });

                    continue;
                }

                var imageContent = new MultipartFormDataContent();
                var streamContent = new StreamContent(d.data);
                streamContent.Headers.ContentType = new MediaTypeHeaderValue(contentType);
                imageContent.Add(streamContent, "file", d.fileName);

                var requestUri = baseUrl;
                if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
                {
                    requestUri = string.Format(requestUri, sellerId, listingId);
                }

                var imageResponse = await client.PostAsync(requestUri, imageContent);
                if (!imageResponse.IsSuccessStatusCode)
                {
                    errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                    {
                        Description = imageResponse.StatusCode.ToString(),
                        ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                    });
                }
                else
                {
                    var json = await imageResponse.Content.ReadAsStringAsync();
                    var img = System.Text.Json.JsonSerializer.Deserialize<Image>(json);

                    imagesIds.Add(img.Id);
                }
            }

            return (imagesIds, errors);
        }
    }
}

Tengo estos tests:

using AutoFixture;
using System.Collections.Generic;
using System;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using Moq;
using System.Net.Http;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Moq.Protected;
using System.Net;
using System.Text;
using System.Threading;
using System.Text.Json;
using FluentAssertions;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ImagesServiceTests : BaseTest
    {
        internal Fixture _fixture;
        private readonly ImagesService _sut = new ImagesService();
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock) => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

        public ImagesServiceTests()
        {
            _fixture = new Fixture();
        }      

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
            Assert.NotEmpty(result.Item1);
            Assert.Empty(result.Item2);
            Assert.Equal(expectedImages.Count, result.Item1.Count);
            Assert.Equal(expectedImages, result.Item1);

            handlerMock.Protected().Verify(
                "SendAsync",
                Times.Once(),
                ItExpr.IsAny<HttpRequestMessage>(),
                ItExpr.IsAny<CancellationToken>());
        }

        [Fact]
        public async Task GetListingImages_ReturnsEmptyListWithError_OnNonSuccess()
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
            Assert.NotNull(result.Item1);
            Assert.Empty(result.Item1);
            Assert.NotEmpty(result.Item2);
            result.Item2.Should().HaveCount(1);
            result.Item2[0].Description.Should().Contain("BadRequest");
        }

        [Fact]
        public async Task GetListingImages_ReturnsError_OnTransportError()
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

            // Act
            var result = await _sut.GetListingImages(client, "https://api.example.com/listings", "abc", new AutoscoutListing());

            // Assert
            Assert.Empty(result.Item1);
            Assert.NotEmpty(result.Item2);
            result.Item2.Should().HaveCount(1);
            result.Item2[0].Description.Should().Contain("boom");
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
    }
}


Me ayudas a añadir alguno comprobando las extensiones tanto correctas como incorrectas?