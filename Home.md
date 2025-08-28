Ahora esto:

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

    sut.Object._campaignService = campaignService.Object;
    sut.Object._imagesService = imagesService.Object;

    // act + assert
    await Assert.ThrowsAsync<PartnerCommunicator.Abstractions.Exceptions.CommunicationException>(
        () => sut.Object.ModifyListing(listingId));
}

Me dice esto:

Message: 
Assert.Throws() Failure: Exception type was not an exact match
Expected: typeof(PartnerCommunicator.Abstractions.Exceptions.CommunicationException)
Actual:   typeof(Moq.MockException)
---- Moq.MockException : ICampaignService.GetPutPayload(AutoscoutListing, AutoscoutListing, True) invocation failed with mock behavior Strict.
All invocations on the mock must have a corresponding setup.

  Stack Trace: 
AutoscoutSubmitCampaignTests_L0.ModifyListing_WhenPutReturnsBadRequest_ShouldThrowCommunicationException() line 438
--- End of stack trace from previous location ---
----- Inner Stack Trace -----
FailForStrictMock.Handle(Invocation invocation, Mock mock) line 182
IInterceptor.Intercept(Invocation invocation) line 27
Interceptor.Intercept(IInvocation underlying) line 107
AbstractInvocation.Proceed()
ICampaignServiceProxy.GetPutPayload(AutoscoutListing omegaEntity, AutoscoutListing remoteEntity, Boolean completePut)
AutoscoutSubmitCampaign.ModifyListing(String listingId) line 262
