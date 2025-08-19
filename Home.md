using System.Net;
using System.Net.Http.Json; // si no lo usas en este método puedes quitarlo
using System.Text.Json;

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
            var autoscoutListing = JsonSerializer.Deserialize<AutoscoutListing>(responseString);
            return autoscoutListing?.Images ?? new List<Guid>();
        }
        catch
        {
            throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {requestUri} with campaignId {requestObject?.Hsn}");
        }
    }

    return new List<Guid>();
}
