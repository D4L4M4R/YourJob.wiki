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
            PropertyNameCaseInsensitive = true
        };

        // POCOs mínimos para deserializar la respuesta
        private sealed class MakeDto
        {
            public int Id { get; set; }
            public string Name { get; set; }
            public List<ModelDto> Models { get; set; }
        }

        private sealed class ModelDto
        {
            public int Id { get; set; }
            public string Name { get; set; }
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

            List<MakeDto> makes = null;
            try
            {
                makes = JsonSerializer.Deserialize<List<MakeDto>>(json, JsonOpts);
            }
            catch (Exception ex)
            {
                throw new Xunit.Sdk.XunitException($"Failed to deserialize payload. Error: {ex.Message}\nPayload (first 500 chars): {json[..Math.Min(500, json.Length)]}");
            }

            makes.Should().NotBeNull("payload must be a JSON array of makes");
            makes!.Count.Should().BeGreaterThan(0, "service should return at least one make for makeId=14");

            // La API suele devolver la lista con la marca filtrada por makeId
            var make14 = makes.Find(m => m.Id == 14);
            make14.Should().NotBeNull("makeId=14 should be present in the response");

            // Validación básica de modelos
            make14!.Models.Should().NotBeNull("make should include models array");
            make14.Models.Count.Should().BeGreaterThan(0, "make 14 should have at least one model defined");
        }
    }
}
