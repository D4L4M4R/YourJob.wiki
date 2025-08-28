// Usa tus entidades existentes
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using FluentAssertions;
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L2")]
    public class ModelsServiceTest_L2 : BaseTest
    {
        private static readonly JsonSerializerOptions JsonOpts = new()
        {
            PropertyNameCaseInsensitive = true // "makes", "id", ...
        };

        // Wrapper mínimo para el payload real
        private sealed class MakesEnvelope
        {
            public List<Make> Makes { get; set; }
        }

        [Fact(Timeout = 30_000)]
        public async Task GetMakes_DeDE_ForMakeId14_ShouldReturnAtLeastOneMakeAndModel()
        {
            // arrange
            var url = "https://listing-creation.api.autoscout24.com/makes?makeId=14&culture=de-DE&marketplace=de";
            using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(25));

            // act
            using var resp = await _httpClient.GetAsync(url, cts.Token);

            // assert: status
            resp.IsSuccessStatusCode.Should().BeTrue($"GET {url} should return 2xx, but was {(int)resp.StatusCode} {resp.StatusCode}");

            var json = await resp.Content.ReadAsStringAsync(cts.Token);
            json.Should().NotBeNullOrWhiteSpace("response must contain JSON");

            MakesEnvelope envelope = null;
            try
            {
                envelope = JsonSerializer.Deserialize<MakesEnvelope>(json, JsonOpts);
            }
            catch (Exception ex)
            {
                throw new Xunit.Sdk.XunitException($"Failed to deserialize payload. Error: {ex.Message}\nPayload (first 500 chars): {json[..Math.Min(500, json.Length)]}");
            }

            envelope.Should().NotBeNull();
            envelope!.Makes.Should().NotBeNull();
            envelope.Makes.Should().NotBeEmpty();

            var make14 = envelope.Makes.Find(m => m.Id == 14);
            make14.Should().NotBeNull("makeId=14 should be present");
            make14!.Models.Should().NotBeNull();
            make14.Models.Should().NotBeEmpty("make 14 should have at least one model");
        }
    }
}
