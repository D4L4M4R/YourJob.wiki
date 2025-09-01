Tengo esto:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class CampaignService : ICampaignService
    {
        public AutoscoutListing GetPutPayload(AutoscoutListing omegaEntity, AutoscoutListing remoteEntity, bool completePut)
        {
			if (omegaEntity == null || remoteEntity == null)
			{
				return null;
			}
			if (completePut)
            {
                //Override metadata
                omegaEntity.Prices = remoteEntity.Prices;
                omegaEntity.LeasingOffers = remoteEntity.LeasingOffers;
                omegaEntity.Images = remoteEntity.Images;

                return omegaEntity;
            }
            else
            {
                remoteEntity.Prices = omegaEntity.Prices;
                remoteEntity.LeasingOffers = omegaEntity.LeasingOffers;

                return remoteEntity;
            }
        }

        public async Task<(AutoscoutListing, List<PartnerCommunicator.Abstractions.Models.Error>)> GetListing(HttpClient client, string baseUrl, string listingId, AutoscoutListing requestObject)
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (string.IsNullOrEmpty(listingId)) throw new ArgumentNullException(nameof(listingId));
            ArgumentNullException.ThrowIfNull(requestObject);
            ArgumentNullException.ThrowIfNull(client);

            List<PartnerCommunicator.Abstractions.Models.Error> errors = [];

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

                return (null, errors);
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

                return (autoscoutListing, errors);
            }
            else
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = httpResponse.StatusCode.ToString(),
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });
            }

            return (null, errors);
        }
    }
}


Con estos tests:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using Moq;
using Moq.Protected;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.Services
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignServiceTests_L0
    {
        private readonly CampaignService _sut = new CampaignService();
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock) => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

        [Fact]
        public async Task GetListing_ReturnsMappedListing_On200Ok()
        {
            // Arrange
            var baseUrl = "https://api.example.com/listings";
            var listingId = "abc-123";
            var expectedImages = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() };
            var responseObject = new AutoscoutListing
            {
                CrossReferenceId = listingId,
                Images = expectedImages
            };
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
            var result = await _sut.GetListing(client, baseUrl, listingId, new AutoscoutListing { Hsn = "HSN-001" });

            // Assert
            Assert.NotNull(result.Item1);
            Assert.Empty(result.Item2);
            Assert.Equal(expectedImages.Count, result.Item1.Images.Count);
            Assert.Equal(listingId, result.Item1.CrossReferenceId);

            handlerMock.Protected().Verify(
                "SendAsync",
                Times.Once(),
                ItExpr.IsAny<HttpRequestMessage>(),
                ItExpr.IsAny<CancellationToken>());
        }

        [Fact]
        public async Task GetListing_ReturnsNullWithError_OnNonSuccess()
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
            var result = await _sut.GetListing(client, "https://api.example.com/listings", "abc", new AutoscoutListing());

            // Assert
            Assert.Null(result.Item1);
            Assert.NotNull(result.Item2);
            Assert.NotEmpty(result.Item2);
            result.Item2.Should().HaveCount(1);
            result.Item2[0].Description.Should().Contain("BadRequest");
        }

        [Fact]
        public async Task GetListing_ReturnsError_OnTransportError()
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
            var result = await _sut.GetListing(client, "https://api.example.com/listings", "abc", new AutoscoutListing());

            // Assert
            Assert.Null(result.Item1);
            Assert.NotEmpty(result.Item2);
            result.Item2.Should().HaveCount(1);
            result.Item2[0].Description.Should().Contain("boom");
        }

        [Theory]
        [InlineData(null, "abc", "hsn", "baseUrl")]
        [InlineData("", "abc", "hsn", "baseUrl")]
        [InlineData("https://api.example.com/listings", null, "hsn", "listingId")]
        [InlineData("https://api.example.com/listings", "", "hsn", "listingId")]
        public async Task GetListing_Throws_OnArgNullOrEmpty(string baseUrl, string listingId, string hsn, string paramName)
        {
            var client = CreateHttpClient(new Mock<HttpMessageHandler>(MockBehavior.Loose));
            var req = new AutoscoutListing { Hsn = hsn };

            var ex = await Assert.ThrowsAsync<ArgumentNullException>(() =>
                _sut.GetListing(client, baseUrl, listingId, req));

            Assert.Equal(paramName, ex.ParamName);
        }
    }
}

Necesito tests para cubrir el método GetPutPayload