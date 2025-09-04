Tengo este servicio:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using PartnerCommunicator.Abstractions.Models;
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ModelsService : IModelsService
    {
        public virtual async Task<(List<Make>, List<Error>)> GetModels(HttpClient client, string baseUrl, string makeId = "")
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (client is null) throw new ArgumentNullException(nameof(client));

            List<Error> errors = [];

            var makesFilter = string.IsNullOrEmpty(makeId) ? "" : $"?makeId={makeId}";
            var requestUri = $"{baseUrl}{makesFilter}";
            HttpResponseMessage httpResponse = null;
            try
            {
                httpResponse = await client.GetAsync(requestUri);
            }
            catch (Exception ex)
            {
                errors.Add(new Error()
                {
                    Description = ex.Message,
                    ErrorType = Error.Type.Warning
                });

                return ([], errors);
            }

            if (httpResponse.IsSuccessStatusCode)
            {
                List<Make> brandsWithModels = [];
                var responseString = await httpResponse.Content.ReadAsStringAsync();

                try
                {
                    var container = System.Text.Json.JsonSerializer.Deserialize<MakeContainer>(responseString);
                    brandsWithModels = container?.Makes;
                }
                catch (Exception ex)
                {
                    errors.Add(new Error()
                    {
                        Description = ex.Message,
                        ErrorType = Error.Type.Warning
                    });
                }

                return (brandsWithModels, errors);
            }

            return ([], errors);
        }
    }
}

Y necesito que cuando me llamen al método GetModels, primero compruebe si está en caché y de ser así, no hacer la llamada a la API y recuperar los datos de caché. Si no está en caché, habría que hacer la llamada y luego cachear los resultados.