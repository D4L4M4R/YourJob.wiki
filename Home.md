Por qué en este test:

 [Fact]
 public async Task SendRequestToMarketplaceAsync_WhenManageImagesReturnsErrors_ShouldReturnFalse_AndAddErrors_AndNotCallDoPatch()
 {
     // arrange
     var sellerId = "SELLER_1";
     var listingId = "LIST_123";
     var expectedUrl = "https://upload.example.com/sellers/{0}/ads/{1}/images";
     var http = new HttpClient();
     var settings = new AutoscoutSettings { SellerId = sellerId };
     var urlSettings = new UrlSettings();

     var sut = new Mock<AutoscoutSubmitImages>("-", http, settings, urlSettings, TestHelper.GetMappingDictionary())
     {
         CallBase = true 
     };

     // campaign with ListingId to avoid nulls
     var campaign = TestHelper.FillCampaign("myCampaign");
     var car = campaign.I18NItems.First().Car;
     car.CustomAttributes ??= new List<CustomAttribute>();
     car.CustomAttributes.Add(new CustomAttribute { Key = Constants.ListingId, Value = "LIST_123" });
     sut.Object._campaign = campaign;

     // ManageImages returns error
     var errors = new List<Error> { new Error { Description = "bad img", ErrorType = Error.Type.Error } };
     //sut.Setup(x => x.ManageImages("LIST_123", It.IsAny<Car>(), campaign))
     //   .ReturnsAsync((new List<Guid>(), errors));

     // mock ImagesService
     (List<Guid>, List<Error>) returned = (
     [
         Guid.NewGuid(),
         Guid.NewGuid()
     ],
     errors);

     var imagesServiceMock = new Mock<IImagesService>();
     imagesServiceMock
         .Setup(s => s.SendImages(
             It.IsAny<HttpClient>(),
             campaign.CampaignId,
             sellerId,
             listingId,
             expectedUrl,
             It.IsAny<IEnumerable<Uri>>()))
         .ReturnsAsync(returned)
         .Verifiable();

     sut.Object._imagesService = imagesServiceMock.Object;

     // DoPatchCall not called
     sut.Setup(x => x.DoPatchCall(It.IsAny<List<Guid>>(), It.IsAny<string>()))
        .Throws(new Exception("Should not be called"));

     // act
     var ok = await sut.Object.SendRequestToMarketplaceAsync();

     // assert
     ok.Should().BeFalse("there were image errors");
     sut.Object.Errors.Should().ContainSingle()
         .Which.Description.Should().Be("bad img");
     sut.Verify(x => x.ManageImages("LIST_123", It.IsAny<Car>(), campaign), Times.Once);
     sut.Verify(x => x.DoPatchCall(It.IsAny<List<Guid>>(), It.IsAny<string>()), Times.Never);
 }

Me da este mensaje de error:

Message: 
System.NullReferenceException : Object reference not set to an instance of an object.

En la función ManageImages, la línea
var results = await _imagesService.SendImages(_httpClient, campaignParam.CampaignId, _settings.SellerId, id, _urlSettings.SubmitImagesUrl, images);

devuelve (null, null)

por qué si lo he configurado en el test con la variable imagesServiceMock?