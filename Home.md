[Theory]
[InlineData(null, "Ocupacion", "Gender", "Nationality")]
[InlineData("Street", null, "Gender", "Nationality")]
[InlineData("Street", "Ocupacion", null, "Nationality")]
[InlineData("Street", "Ocupacion", "Gender", null)]
[InlineData(null, null, null, null)]
public void ParseOrder_WhenCustomerInfoHasNullFields_DoesNotThrow(
    string streetType, string occupation, string gender, string nationality)
{
    // Arrange
    var order = new PartnerOrderModel
    {
        CustomerInfo = new Omega.Business.Models.CustomerModel
        {
            StreetType = streetType,
            Occupation = occupation,
            Gender = gender,
            Nationality = nationality
        }
    };

    var campaign = new CampaignDocument
    {
        CountrySource = "ES",
        CountrySourceParsed = "ES",
        MarketplaceId = "MK1"
    };

    var masterData = new MappingDictionary("tenant", "ES", new List<MappingDictionary.MappingValue>());

    _mockMasterDataService.Setup(x =>
        x.MapDataBetweenTenants(It.IsAny<string>(), It.IsAny<string>()))
        .Returns(masterData);

    var sut = GetTestableOrderServiceBase();

    // Act
    var result = sut.CallParseOrder(order, campaign, "tenant", useMapping: true);

    // Assert
    result.CountrySource.Should().Be("ES");
    result.Owner.Should().Be("ES");
}
