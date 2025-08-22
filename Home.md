using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using Moq;
using Moq.Protected;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ModelsServiceTest_L0 : BaseTest
    {
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock)
            => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };

        [Fact]
        public async Task GetModels_WhenOk_NoMakeId_ShouldReturnList_AndNoErrors()
        {
            // arrange
            var baseUrl = "https://api.example.com";
            var expectedUrl = $"{baseUrl}/makes";

            // JSON válido (lista de objetos vacíos es suficiente para contar)
            var json = "[{},{}]";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);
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
                });

            var client = CreateHttpClient(handler);
            var sut = new ModelsService();

            // act
            var (makes, errors) = await sut.GetModels(client, baseUrl);

            // assert
            makes.Should().NotBeNull();
            makes.Should().HaveCount(2, "the JSON contains two items");
            errors.Should().BeEmpty("on 200 + valid JSON there should be no errors");
        }

        [Fact]
        public async Task GetModels_WhenOk_WithMakeId_ShouldCallUrlWithQuery_AndReturnList()
        {
            // arrange
            var baseUrl = "https://api.example.com";
            var makeId = "42";
            var expectedUrl = $"{baseUrl}/makes?makeId={makeId}";
            var json = "[{}]";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);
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
                });

            var client = CreateHttpClient(handler);
            var sut = new ModelsService();

            // act
            var (makes, errors) = await sut.GetModels(client, baseUrl, makeId);

            // assert
            makes.Should().HaveCount(1);
            errors.Should().BeEmpty();
        }

        [Fact]
        public async Task GetModels_WhenOk_ButInvalidJson_ShouldReturnEmptyList_AndOneError()
        {
            // arrange
            var baseUrl = "https://api.example.com";
            var expectedUrl = $"{baseUrl}/makes";
            var invalidJson = "{ not-json";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handler.Protected()
                .Setup<Task<HttpResponseMessage>>(
                    "SendAsync",
                    ItExpr.Is<HttpRequestMessage>(r =>
                        r.Method == HttpMethod.Get &&
                        r.RequestUri!.ToString() == expectedUrl),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK)
                {
                    Content = new StringContent(invalidJson, Encoding.UTF8, "application/json")
                });

            var client = CreateHttpClient(handler);
            var sut = new ModelsService();

            // act
            var (makes, errors) = await sut.GetModels(client, baseUrl);

            // assert
            makes.Should().NotBeNull().And.BeEmpty("invalid JSON cannot be deserialized to List<Make>");
            errors.Should().HaveCount(1, "a deserialization error should be reported");
            errors[0].ErrorType.Should().Be(Error.Type.Error);
        }

        [Fact]
        public async Task GetModels_WhenTransportThrows_ShouldReturnEmptyList_AndOneError()
        {
            // arrange
            var baseUrl = "https://api.example.com";
            var expectedUrl = $"{baseUrl}/makes";

            var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handler.Protected()
                .Setup<Task<HttpResponseMessage>>(
                    "SendAsync",
                    ItExpr.IsAny<HttpRequestMessage>(),
                    ItExpr.IsAny<CancellationToken>())
                .ThrowsAsync(new InvalidOperationException("boom"));

            var client = CreateHttpClient(handler);
            var sut = new ModelsService();

            // act
            var (makes, errors) = await sut.GetModels(client, baseUrl);

            // assert
            makes.Should().NotBeNull().And.BeEmpty("transport failure returns empty list");
            errors.Should().HaveCount(1, "transport errors are collected in the error list");
            errors[0].Description.Should().Contain("boom");
        }

        [Fact]
        public async Task GetModels_WhenBaseUrlIsEmpty_ShouldThrowArgumentNullException()
        {
            var sut = new ModelsService();
            await Assert.ThrowsAsync<ArgumentNullException>(() =>
                sut.GetModels(new HttpClient(), "", ""));
        }

        [Fact]
        public async Task GetModels_WhenClientIsNull_ShouldThrowArgumentNullException()
        {
            var sut = new ModelsService();
            await Assert.ThrowsAsync<ArgumentNullException>(() =>
                sut.GetModels(null, "https://api.example.com", ""));
        }
    }
}
