Ahora necesito tests L0 para esta función como hemos hecho antes:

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
        public async Task<(List<Make>, List<Error>)> GetModels(HttpClient client, string baseUrl, string makeId = "")
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (client is null) throw new ArgumentNullException(nameof(client));

            List<Error> errors = new List<Error>();

            var makesFilter = string.IsNullOrEmpty(makeId) ? "" : $"?makeId={makeId}";
            var requestUri = $"{baseUrl}/makes{makesFilter}";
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
                    ErrorType = Error.Type.Error
                });
            }

            if (httpResponse.IsSuccessStatusCode)
            {
                List<Make> brandsWithModels = new();
                var responseString = await httpResponse.Content.ReadAsStringAsync();

                try
                {
                    brandsWithModels = System.Text.Json.JsonSerializer.Deserialize<List<Make>>(responseString);
                }
                catch (Exception ex)
                {
                    errors.Add(new Error()
                    {
                        Description = ex.Message,
                        ErrorType = Error.Type.Error
                    });
                }

                return (brandsWithModels, errors);
            }

            return ([], errors);
        }
    }
}


Este es el boilerplate:

using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ModelsServiceTest_L0: BaseTest
    {
        public ModelsServiceTest_L0() : base()
        {
            
        }


    }
}
