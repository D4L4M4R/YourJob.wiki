Tengo esto:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http.Headers;
using System.Net.Http;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services
{
    public class ImagesService : IImagesService
    {
		private const string IMAGE_CONTENTTYPE = "image/jpeg";

        public async Task<(List<Guid>, List<PartnerCommunicator.Abstractions.Models.Error>)> GetListingImages(HttpClient client, string baseUrl, string listingId, AutoscoutListing requestObject)
        {
            if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentNullException(nameof(baseUrl));
            if (string.IsNullOrEmpty(listingId)) throw new ArgumentNullException(nameof(listingId));
            if (requestObject is null) throw new ArgumentNullException(nameof(requestObject));
            if (client is null) throw new ArgumentNullException(nameof(client));

            List<PartnerCommunicator.Abstractions.Models.Error> errors = new();

            var requestUri = $"{baseUrl}/{listingId}";
            HttpResponseMessage httpResponse = null;
            try
            {
                httpResponse = await client.GetAsync(requestUri);
            }
            catch (Exception ex)
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = ex.Message,
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });

                return ([], errors);
            }

            if (httpResponse.IsSuccessStatusCode)
            {
                var responseString = await httpResponse.Content.ReadAsStringAsync();

                AutoscoutListing autoscoutListing = new();

                try
                {
                    autoscoutListing = System.Text.Json.JsonSerializer.Deserialize<AutoscoutListing>(responseString);
                }
                catch (Exception ex)
                {
                    errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                    {
                        Description = ex.Message,
                        ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                    });
                }

                return (autoscoutListing?.Images ?? [], errors);
            }
            else
            {
                errors.Add(new PartnerCommunicator.Abstractions.Models.Error()
                {
                    Description = httpResponse.StatusCode.ToString(),
                    ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
                });
            }

            return ([], errors);
        }

        public async Task<Dictionary<string, Guid>> SendImages(HttpClient client, string campaignId, string sellerId, string listingId, string baseUrl, IEnumerable<Uri> imageUris)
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
            client.DefaultRequestHeaders.Add("X-Autoscout-Insertion-Request-Id", campaignId);

            using var provider = new ImagesProvider();
            var data = provider.ConvertUrisToStream(imageUris);

            await foreach (var d in data)
            {
                var imageContent = new MultipartFormDataContent();
                var streamContent = new StreamContent(d.data);
                streamContent.Headers.ContentType = new MediaTypeHeaderValue(IMAGE_CONTENTTYPE);
                imageContent.Add(streamContent, "file", d.fileName);

                var requestUri = baseUrl;
                if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
                {
                    requestUri = string.Format(requestUri, sellerId, listingId);
                }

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
    }
}

Y necesito comprobar que las imágenes que me llegan son jpg o png