Tengo este método que quiero testear:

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
                var request = new HttpRequestMessage(HttpMethod.Get, requestUri)
                {
                    Content = JsonContent.Create(requestObject)
                };
                httpResponse = await client.SendAsync(request);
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
                    var autoscoutListing = System.Text.Json.JsonSerializer.Deserialize<AutoscoutListing>(responseString);

                    return autoscoutListing.Images;
                }
                catch
                {
                    throw new CommunicationException(httpResponse.StatusCode, httpResponse.ReasonPhrase, $"Error calling to {requestUri} with campaignId {requestObject?.Hsn}");
                }
            }

            return [];
        }

Estoy creando este test, pero no sé cómo testear el código del método:

    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ImagesServiceTests: BaseTest
    {
        internal Fixture _fixture;
        public ImagesServiceTests()
        {
            _fixture = new Fixture();
        }

		[Fact]
        public async Task GetListingImages()
        {
			//Arrange
            var mockService = new Mock<IImagesService>();
            mockService.Setup(p => p.GetListingImages(It.IsAny<HttpClient>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<AutoscoutListing>())).ReturnsAsync(new List<Guid>());

        }
    }

Hay alguna forma de hacer un tests L0 que pruebe que mapea la respuesta de la api a lo que quiero devolver? En caso afirmativo cómo se haría? Y en caso negativo, qué tests L0 puedo hacer para probar este método?