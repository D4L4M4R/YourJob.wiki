Vale y ahora que hemos actualizado ImagesProvider y que SendImages queda así:

public async Task<(List<Guid>, List<PartnerCommunicator.Abstractions.Models.Error>)> SendImages(HttpClient client, string campaignId, string sellerId, string listingId, string baseUrl, IEnumerable<Uri> imageUris)
{
    List<Guid> imagesIds = new ();
    List<PartnerCommunicator.Abstractions.Models.Error> errors = new();

    ArgumentNullException.ThrowIfNull(client);

    if (imageUris?.Count() == 0)
    {
        return ([], []);
    }

    if (string.IsNullOrWhiteSpace(campaignId))
    {
        throw new ArgumentException($"'{nameof(campaignId)}' cannot be null or whitespace.", nameof(campaignId));
    }

    if (string.IsNullOrWhiteSpace(sellerId))
    {
        throw new ArgumentException($"'{nameof(sellerId)}' cannot be null or whitespace.", nameof(sellerId));
    }
    client.DefaultRequestHeaders.Add("X-Autoscout-Insertion-Request-Id", campaignId);

    using var provider = new ImagesProvider(client);
    var data = provider.ConvertUrisToStream(imageUris);

    await foreach (var d in data)
    {
        // Detect file extension
        var ext = Path.GetExtension(d.fileName)?.ToLowerInvariant();
        string contentType = ext switch
        {
            ".jpg" or ".jpeg" => "image/jpeg",
            ".png" => "image/png",
            _ => null
        };

        if (contentType is null)
        {
            errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
            {
                Description = $"Image extension {ext} not suported for file {d.fileName}",
                ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
            });

            continue;
        }

        var imageContent = new MultipartFormDataContent();
        var streamContent = new StreamContent(d.data);
        streamContent.Headers.ContentType = new MediaTypeHeaderValue(contentType);
        imageContent.Add(streamContent, "file", d.fileName);

        var requestUri = baseUrl;
        if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
        {
            requestUri = string.Format(requestUri, sellerId, listingId);
        }

        var imageResponse = await client.PostAsync(requestUri, imageContent);
        if (!imageResponse.IsSuccessStatusCode)
        {
            errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
            {
                Description = imageResponse.StatusCode.ToString(),
                ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
            });
        }
        else
        {
            var json = await imageResponse.Content.ReadAsStringAsync();
            var img = System.Text.Json.JsonSerializer.Deserialize<Image>(json);

            imagesIds.Add(img.Id);
        }
    }

    return (imagesIds, errors);
}

Cómo quedarían los tests?