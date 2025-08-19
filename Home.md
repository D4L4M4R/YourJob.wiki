De estos dos tests:

[Fact]
public async Task SendRequestToMarketplaceAsync_WithCorrectServiceResult_ShouldNotHaveErrorsAndReturnTrue()
{
    // arrange — ÉXITO: diccionario NO vacío
    var op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
    var campaign = TestHelper.FillCampaign("myCampaign");
    var mockService = new Mock<IImagesService>();

    mockService
        .Setup(p => p.SendImages(
            It.IsAny<HttpClient>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<IEnumerable<Uri>>()))
        .ReturnsAsync(new Dictionary<string, Guid>
        {
            { "front.jpg", Guid.NewGuid() }
        });

    op._imagesService = mockService.Object;
    op._campaign = campaign;

    // act
    var result = await op.SendRequestToMarketplaceAsync();

    // assert
    result.Should().BeTrue();
    op.Errors.Should().BeEmpty();

    // arrange — FALLO: diccionario vacío (o null si así lo tratáis)
    op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
    mockService = new Mock<IImagesService>();

    mockService
        .Setup(p => p.SendImages(
            It.IsAny<HttpClient>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<IEnumerable<Uri>>()))
        .ReturnsAsync(new Dictionary<string, Guid>());

    op._imagesService = mockService.Object;
    op._campaign = campaign;

    // act
    result = await op.SendRequestToMarketplaceAsync();

    // assert
    result.Should().BeFalse();
    op.Errors.Should().HaveCount(1);
    op.Errors.FirstOrDefault().ErrorType.Should().Be(Error.Type.Error);
}

[Fact]
public async Task ReadInformation_WithNoImages_ShouldReturnFalse()
{
    // arrange — images in campaign
    var op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
    var campaign = TestHelper.FillCampaign("myCampaign");
    var mockService = new Mock<IImagesService>();

    mockService
        .Setup(p => p.SendImages(
            It.IsAny<HttpClient>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<IEnumerable<Uri>>()))
        .ReturnsAsync(new Dictionary<string, Guid>
        {
            { "front.jpg", Guid.NewGuid() }
        });

    op._imagesService = mockService.Object;
    op._campaign = campaign;

    // act
    var result = await op.ReadInformation();

    // assert
    result.Should().BeTrue();
    op.Errors.Should().HaveCount(0);

    // arrange — campaign without
    op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
    campaign = TestHelper.FillCampaign("myCampaign");
    campaign.I18NItems.FirstOrDefault().Car.Images = null;
    campaign.I18NItems.FirstOrDefault().Car.OtherImages = null;

    op._imagesService = mockService.Object;
    op._campaign = campaign;

    // act
    result = await op.ReadInformation();

    // assert
    result.Should().BeFalse();
    op.Errors.Should().HaveCount(1);
    op.Errors.FirstOrDefault().ErrorType.Should().Be(Error.Type.Error);
}

Tengo estos errores:

 Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.ImagesServiceTests.ReadInformation_WithNoImages_ShouldReturnFalse
   Source: ImagesServiceTests.cs line 141
   Duration: 3 ms

  Message: 
Expected result to be False, but found True.

  Stack Trace: 
LateBoundTestFramework.Throw(String message)
DefaultAssertionStrategy.HandleFailure(String message)
AssertionScope.AddPreFormattedFailure(String formattedFailureMessage)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(String message, Object[] args)
BooleanAssertions`1.BeFalse(String because, Object[] becauseArgs)
ImagesServiceTests.ReadInformation_WithNoImages_ShouldReturnFalse() line 184
--- End of stack trace from previous location ---

y

 Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.ImagesServiceTests.SendRequestToMarketplaceAsync_WithCorrectServiceResult_ShouldNotHaveErrorsAndReturnTrue
   Source: ImagesServiceTests.cs line 84
   Duration: 172 ms

  Message: 
Expected result to be False, but found True.

  Stack Trace: 
LateBoundTestFramework.Throw(String message)
DefaultAssertionStrategy.HandleFailure(String message)
AssertionScope.AddPreFormattedFailure(String formattedFailureMessage)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(String message, Object[] args)
BooleanAssertions`1.BeFalse(String because, Object[] becauseArgs)
ImagesServiceTests.SendRequestToMarketplaceAsync_WithCorrectServiceResult_ShouldNotHaveErrorsAndReturnTrue() line 135
--- End of stack trace from previous location ---