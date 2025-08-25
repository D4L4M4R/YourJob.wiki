public async Task<Dictionary<string, Guid>> SendImages(
    HttpClient client, string campaignId, string sellerId, string listingId,
    string baseUrl, IEnumerable<Uri> imageUris)
{
    Dictionary<string, Guid> imagesIds = new();

    if (imageUris?.Count() == 0)
    {
        return null;
    }
    ArgumentNullException.ThrowIfNull(client);

    if (string.IsNullOrWhiteSpace(campaignId))
        throw new ArgumentException($"'{nameof(campaignId)}' cannot be null or whitespace.", nameof(campaignId));

    if (string.IsNullOrWhiteSpace(sellerId))
        throw new ArgumentException($"'{nameof(sellerId)}' cannot be null or whitespace.", nameof(sellerId));

    client.DefaultRequestHeaders.Add("X-Autoscout-Insertion-Request-Id", campaignId);

    using var provider = new ImagesProvider();
    var data = provider.ConvertUrisToStream(imageUris);

    await foreach (var d in data)
    {
        // --- 1. Detect file extension ---
        var ext = Path.GetExtension(d.fileName)?.ToLowerInvariant();
        string contentType = ext switch
        {
            ".jpg" or ".jpeg" => "image/jpeg",
            ".png"            => "image/png",
            _ => null
        };

        if (contentType is null)
        {
            // aquí puedes decidir: o lanzar excepción o ignorar
            throw new NotSupportedException($"File type not supported: {d.fileName}");
        }

        // --- 2. Crear el content con el tipo correcto ---
        var imageContent = new MultipartFormDataContent();
        var streamContent = new StreamContent(d.data);
        streamContent.Headers.ContentType = new MediaTypeHeaderValue(contentType);
        imageContent.Add(streamContent, "file", d.fileName);

        // --- 3. Construir la URL final ---
        var requestUri = baseUrl;
        if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
        {
            requestUri = string.Format(requestUri, sellerId, listingId);
        }

        // --- 4. Hacer la llamada ---
        var imageResponse = await client.PostAsync(requestUri, imageContent);
        if (!imageResponse.IsSuccessStatusCode)
        {
            imagesIds[d.fileName] = Guid.Empty;
        }
        else
        {
            var json = await imageResponse.Content.ReadAsStringAsync();
            var img = System.Text.Json.JsonSerializer.Deserialize<Image>(json);
            imagesIds[d.fileName] = img.Id;
        }
    }

    return imagesIds;
}
