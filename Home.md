[Fact]
public void ParseOrder_WhenMapDataBetweenTenantsThrows_LogsErrorAndSetsFallbackValues()
{
    // Arrange
    var customerInfo = new PartnerOrderModel.Customer
    {
        StreetType = "CALLE",
        Occupation = "Ingeniero",
        Gender = "M",
        Nationality = "ES"
    };

    var orderModel = new PartnerOrderModel
    {
        CustomerInfo = customerInfo
    };

    var campaign = new CampaignDocument
    {
        MarketplaceId = "MKP001",
        CountrySource = "ES",
        CountrySourceParsed = "ES"
    };

    var loggerMock = new Mock<IPlasmaLogger>();
    var masterDataServiceMock = new Mock<IMasterDataService>();
    masterDataServiceMock
        .Setup(x => x.MapDataBetweenTenants("tenant", "ES"))
        .Throws(new Exception("mapping failed"));

    var sut = new TestableOrderServiceBase(loggerMock.Object, masterDataServiceMock.Object);

    // Act
    var result = sut.InvokeParseOrder(orderModel, campaign, "tenant", useMapping: true);

    // Assert
    result.CountrySource.Should().Be("ES");
    result.Owner.Should().Be("ES");

    // Como data es null, los valores originales o por defecto deberían mantenerse
    result.CustomerInfo.StreetType.Should().Be("CL"); // fallback porque es ES
    result.CustomerInfo.Occupation.Should().Be("Ingeniero"); // capitalized por defecto
    result.CustomerInfo.Gender.Should().Be("M"); // sin cambios
    result.CustomerInfo.Nationality.Should().Be("ES"); // sin cambios

    loggerMock.Verify(x => x.WriteLog(
        "MapDataBetweenTenants",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("FROM MKP001 TO ES")),
        It.IsAny<string>()),
        Times.Once);
}
