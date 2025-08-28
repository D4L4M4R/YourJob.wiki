Ahora necesito saber por qué en este:

[Fact]
public async Task ModifyListing_WhenPutReturnsBadRequest_ShouldThrowCommunicationException()
{
    // arrange
    var sellerId = "SELL-3";
    var baseUrl = "https://api.example.com/customers/{0}/listings";
    var listingId = "ext777";
    var expectedPutUrl = $"https://api.example.com/customers/{sellerId}/listings/{listingId}";

    var handler = new Mock<HttpMessageHandler>(MockBehavior.Strict);

    // PUT 400
    handler.Protected()
           .Setup<Task<HttpResponseMessage>>("SendAsync",
               ItExpr.Is<HttpRequestMessage>(r =>
                   r.Method == HttpMethod.Put &&
                   r.RequestUri!.ToString() == expectedPutUrl),
               ItExpr.IsAny<CancellationToken>())
           .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.BadRequest)
           {
               Content = new StringContent("{\"errors\":[{\"code\":\"E001\",\"message\":\"Bad data\"}]}", Encoding.UTF8, "application/json")
           });

    var client = CreateHttpClient(handler);

    var settings = new AutoscoutSettings { SellerId = sellerId };
    var urlSettings = new UrlSettings();

    var sut = new Mock<AutoscoutSubmitCampaign>(baseUrl, urlSettings, client, settings, TestHelper.GetMappingDictionary())
    {
        CallBase = true
    };

    sut.Object.SetComponentSettings();
    sut.Object.RequestObject = new AutoscoutListing { CrossReferenceId = "XREF-3" };

    var imagesService = new Mock<IImagesService>(MockBehavior.Strict);
    var campaignService = new Mock<ICampaignService>(MockBehavior.Strict);

    campaignService.Setup(s => s.GetListing(client, $"{string.Format(baseUrl, sellerId)}/{listingId}", listingId, sut.Object.RequestObject))
               .ReturnsAsync((new AutoscoutListing { Images = [Guid.NewGuid()] }, []));

    sut.Object._imagesService = imagesService.Object;

    // act + assert
    await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
        () => sut.Object.ModifyListing(listingId));
}

Me devuelve este error:

Message: 
Assert.Throws() Failure: No exception was thrown
Expected: typeof(PartnerCommunicator.Abstractions.Exceptions.CommunicationException)

  Stack Trace: 
AutoscoutSubmitCampaignTests_L0.ModifyListing_WhenPutReturnsBadRequest_ShouldThrowCommunicationException() line 437
--- End of stack trace from previous location ---