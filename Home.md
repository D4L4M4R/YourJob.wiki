using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Microsoft.Extensions.Caching.Memory;
using PartnerCommunicator.Abstractions.Models;
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ModelsService : IModelsService
    {
        private readonly IMemoryCache _cache;
        private readonly TimeSpan _ttl;

        // TTL por defecto: 30 minutos (puedes cambiarlo desde el ctor)
        public ModelsService(IMemoryCache cache, TimeSpan? ttl = null)
        {
            _cache = cache ?? throw new ArgumentNullException(nameof(cache));
            _ttl = ttl ?? TimeSpan.FromMinutes(30);
        }

        public virtual async Task<(List<Make>, List<Error>)> GetModels(HttpClient client, string baseUrl, string makeId = "")
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (client is null) throw new ArgumentNullException(nameof(client));

            var errors = new List<Error>();
            var cacheKey = BuildCacheKey(baseUrl, makeId);

            // 1) Intentar cache
            if (_cache.TryGetValue(cacheKey, out List<Make> cached))
            {
                return (cached, errors); // sin errores: es un acierto de caché
            }

            // 2) No estaba en caché => llamada HTTP
            var makesFilter = string.IsNullOrEmpty(makeId) ? "" : $"?makeId={makeId}";
            var requestUri = $"{baseUrl}{makesFilter}";
            HttpResponseMessage httpResponse = null;

            try
            {
                httpResponse = await client.GetAsync(requestUri);
            }
            catch (Exception ex)
            {
                errors.Add(new Error
                {
                    Description = ex.Message,
                    ErrorType = Error.Type.Warning
                });

                return (new List<Make>(), errors);
            }

            if (httpResponse.IsSuccessStatusCode)
            {
                List<Make> brandsWithModels = new();
                var responseString = await httpResponse.Content.ReadAsStringAsync();

                try
                {
                    var container = System.Text.Json.JsonSerializer.Deserialize<MakeContainer>(responseString);
                    brandsWithModels = container?.Makes ?? new List<Make>();

                    // 3) Guardar en caché si hay datos válidos
                    _cache.Set(cacheKey, brandsWithModels, _ttl);
                }
                catch (Exception ex)
                {
                    errors.Add(new Error
                    {
                        Description = ex.Message,
                        ErrorType = Error.Type.Warning
                    });
                }

                return (brandsWithModels, errors);
            }

            // No éxito HTTP => no cacheamos
            return (new List<Make>(), errors);
        }

        private static string BuildCacheKey(string baseUrl, string makeId)
            => $"makes::{baseUrl}::makeId={makeId ?? string.Empty}";
    }
}
