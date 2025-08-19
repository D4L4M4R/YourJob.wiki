Ahora necesito tests para este método Pero no hace falta que sean tan profundos como con el anterior método:

public async Task<Dictionary<string, Guid>> SendImages(HttpClient client, string campaignId, string sellerId, string adId, string baseUrl, IEnumerable<Uri> imageUris)
{
    Dictionary<string, Guid> imagesIds = new Dictionary<string, Guid>();


    if (imageUris?.Count() == 0)
    {
        return null;
    }
    ArgumentNullException.ThrowIfNull(client);

    if (string.IsNullOrWhiteSpace(campaignId))
    {
        throw new ArgumentException($"'{nameof(campaignId)}' cannot be null or whitespace.", nameof(campaignId));
    }

    if (string.IsNullOrWhiteSpace(sellerId))
    {
        throw new ArgumentException($"'{nameof(sellerId)}' cannot be null or whitespace.", nameof(sellerId));
    }
    client.DefaultRequestHeaders.Add("X-Mobile-Insertion-Request-Id", campaignId);

    using var provider = new ImagesProvider();
    var data = provider.ConvertUrisToStream(imageUris);

    await foreach (var d in data)
    {
        var imageContent = new MultipartFormDataContent();
        var streamContent = new StreamContent(d.data);
        streamContent.Headers.ContentType = new MediaTypeHeaderValue("image/jpeg");
        imageContent.Add(streamContent, "file", d.fileName);

        var requestUri = baseUrl;
        if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
        {
            requestUri = string.Format(requestUri, sellerId, adId);
        }

        //https://services.mobile.de/seller-api/sellers/{0}/ads/{1}/images

        var imageResponse = await client.PostAsync(requestUri, imageContent);
        if (!imageResponse.IsSuccessStatusCode)
        {
            imagesIds.Add(d.fileName, Guid.Empty);
        }
        else
        {
            var json = await imageResponse.Content.ReadAsStringAsync();
            var img = System.Text.Json.JsonSerializer.Deserialize<Image>(json);

            imagesIds.Add(d.fileName, img.Id);
        }
    }

    return imagesIds;
}

