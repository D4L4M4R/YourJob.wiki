using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json; // Instalar con: dotnet add package Newtonsoft.Json

public class Program
{
    public static async Task Main(string[] args)
    {
        var customerId = "TU_CUSTOMER_ID";
        var baseUrl = "https://api.autoscout24.com"; // Ajusta según tu servidor del swagger
        var token = "TU_TOKEN_O_AUTH"; // si aplica

        var httpClient = new HttpClient();

        // Autenticación si es Bearer
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);

        // Headers opcionales
        httpClient.DefaultRequestHeaders.Add("X-Testmode", "true");
        httpClient.DefaultRequestHeaders.Add("x-request-client-is-listing-form", "false");

        // Parámetro opcional en query
        var culture = "en-GB"; // o null si no lo usas
        var url = $"{baseUrl}/customers/{customerId}/listings";
        if (!string.IsNullOrEmpty(culture))
            url += $"?culture={Uri.EscapeDataString(culture)}";

        // Ejemplo de body mínimo según el schema ListingPayload
        var payload = new
        {
            availability = new
            {
                availableFrom = "2025-09-01"
            },
            bodyType = "SUV",
            make = "Toyota",
            offerType = "U", // ejemplo de OfferType
            publication = new
            {
                status = "published"
            },
            prices = new
            {
                consumerPriceGross = 15000,
                currency = "EUR"
            },
            vehicleType = "car"
        };

        var json = JsonConvert.SerializeObject(payload);
        var content = new StringContent(json, Encoding.UTF8, "application/json");

        var response = await httpClient.PostAsync(url, content);

        if (response.IsSuccessStatusCode)
        {
            var responseData = await response.Content.ReadAsStringAsync();
            Console.WriteLine("Respuesta OK:");
            Console.WriteLine(responseData);
        }
        else
        {
            Console.WriteLine($"Error: {response.StatusCode}");
            Console.WriteLine(await response.Content.ReadAsStringAsync());
        }
    }
}


🔹 Notas importantes:

He puesto baseUrl genérico, cámbialo por el del servers en tu YAML.

El payload lo he simplificado con campos mínimos obligatorios según el ListingPayload del swagger, pero probablemente tengas que completarlo con las propiedades de ListingPayloadSharedAllSellers y ListingPayloadSharedDealerOnly.

Si no usas autenticación Bearer, elimina la línea del Authorization.

Si algunos headers opcionales no los quieres, elimínalos.