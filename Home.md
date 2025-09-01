[Fact]
public async Task SendRequestToMarketplaceAsync_WhenManageImagesReturnsErrors_ShouldReturnFalse_AndAddErrors_AndNotCallDoPatch()
{
    // arrange
    var http = new HttpClient();
    var settings = new AutoscoutSettings();
    var urlSettings = new UrlSettings();

    var sut = new Mock<AutoscoutSubmitImages>("-", http, settings, urlSettings, TestHelper.GetMappingDictionary())
    { CallBase = true };

    // campaña con ListingId para evitar nulls
    var campaign = TestHelper.FillCampaign("myCampaign");
    var car = campaign.I18NItems.First().Car;
    car.CustomAttributes ??= new List<CustomAttribute>();
    car.CustomAttributes.Add(new CustomAttribute { Key = Constants.ListingId, Value = "LIST_123" });
    sut.Object._campaign = campaign;

    // ManageImages devuelve error
    var errors = new List<Error> { new Error { Description = "bad img", ErrorType = Error.Type.Error } };
    sut.Setup(x => x.ManageImages("LIST_123", It.IsAny<Car>(), campaign))
       .ReturnsAsync((new List<Guid>(), errors));

    // DoPatchCall NO debe llamarse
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

[Fact]
public async Task SendRequestToMarketplaceAsync_WhenManageImagesOk_AndDoPatchReturnsTrue_ShouldReturnTrue()
{
    // arrange
    var http = new HttpClient();
    var settings = new AutoscoutSettings();
    var urlSettings = new UrlSettings();

    var sut = new Mock<AutoscoutSubmitImages>("-", http, settings, urlSettings, TestHelper.GetMappingDictionary())
    { CallBase = true };

    var campaign = TestHelper.FillCampaign("myCampaign");
    var car = campaign.I18NItems.First().Car;
    car.CustomAttributes ??= new List<CustomAttribute>();
    car.CustomAttributes.Add(new CustomAttribute { Key = Constants.ListingId, Value = "LIST_OK" });
    sut.Object._campaign = campaign;

    var imageIds = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() };
    sut.Setup(x => x.ManageImages("LIST_OK", It.IsAny<Car>(), campaign))
       .ReturnsAsync((imageIds, new List<Error>()));

    sut.Setup(x => x.DoPatchCall(imageIds, "LIST_OK"))
       .ReturnsAsync(true);

    // act
    var ok = await sut.Object.SendRequestToMarketplaceAsync();

    // assert
    ok.Should().BeTrue();
    sut.Object.Errors.Should().BeEmpty();
    sut.Verify(x => x.ManageImages("LIST_OK", It.IsAny<Car>(), campaign), Times.Once);
    sut.Verify(x => x.DoPatchCall(imageIds, "LIST_OK"), Times.Once);
}

[Fact]
public async Task SendRequestToMarketplaceAsync_WhenManageImagesOk_AndDoPatchReturnsFalse_ShouldReturnFalse()
{
    // arrange
    var http = new HttpClient();
    var settings = new AutoscoutSettings();
    var urlSettings = new UrlSettings();

    var sut = new Mock<AutoscoutSubmitImages>("-", http, settings, urlSettings, TestHelper.GetMappingDictionary())
    { CallBase = true };

    var campaign = TestHelper.FillCampaign("myCampaign");
    var car = campaign.I18NItems.First().Car;
    car.CustomAttributes ??= new List<CustomAttribute>();
    car.CustomAttributes.Add(new CustomAttribute { Key = Constants.ListingId, Value = "LIST_FAIL" });
    sut.Object._campaign = campaign;

    var imageIds = new List<Guid> { Guid.NewGuid() };
    sut.Setup(x => x.ManageImages("LIST_FAIL", It.IsAny<Car>(), campaign))
       .ReturnsAsync((imageIds, new List<Error>()));

    sut.Setup(x => x.DoPatchCall(imageIds, "LIST_FAIL"))
       .ReturnsAsync(false);

    // act
    var ok = await sut.Object.SendRequestToMarketplaceAsync();

    // assert
    ok.Should().BeFalse("DoPatchCall returned false");
    sut.Object.Errors.Should().BeEmpty("no image errors were returned by ManageImages");
    sut.Verify(x => x.ManageImages("LIST_FAIL", It.IsAny<Car>(), campaign), Times.Once);
    sut.Verify(x => x.DoPatchCall(imageIds, "LIST_FAIL"), Times.Once);
}
