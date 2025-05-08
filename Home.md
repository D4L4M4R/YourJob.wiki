[Theory]
[InlineData(null, "Ocupacion", "Gender", "Nationality", "CL", "Ocupacion", "Gender", "Nationality", "StreetType es null, debe tomar valor por defecto")]
[InlineData("Street", null, "Gender", "Nationality", "Street", "Ocupacion", "Gender", "Nationality", "Occupation es null, debe capitalizarse")]
[InlineData("Street", "Ocupacion", null, "Nationality", "Street", "Ocupacion", "Gender", "Nationality", "Gender es null, debe permanecer igual")]
[InlineData("Street", "Ocupacion", "Gender", null, "Street", "Ocupacion", "Gender", "Nationality", "Nationality es null, debe permanecer igual")]
[InlineData(null, null, null, null, "CL", "Ocupacion", "Gender", "Nationality", "Todos son null, se aplican defaults si aplica")]
public void ParseOrder_WhenCustomerInfoHasNullFields_SetsExpectedValues(
    string streetType, string occupation, string gender, string nationality,
    string expectedStreetType, string expectedOccupation, string expectedGender, string expectedNationality,
    string because)
{
    // Arrange
    var customer = new Omega.Business.Models.CustomerModel
    {
        StreetType = streetType,
        Occupation = occupation,
        Gender = gender,
        Nationality = nationality
    };

    var order = new PartnerOrderModel { CustomerInfo = customer };

    var campaign = new CampaignDocument
    {
        CountrySource = "ES",
        CountrySourceParsed = "ES",
        MarketplaceId = "MK1"
    };

    var masterData = new MappingDictionary("tenant", "ES", new List<MappingDictionary.MappingValue>())
    {
        { FieldType.o_streetType, "CL" },
        { FieldType.o_occupation, "Ocupacion" },
        { FieldType.o_gender, "Gender" },
        { FieldType.o_nationality, "Nationality" }
    };

    _mockMasterDataService
        .Setup(x => x.MapDataBetweenTenants(It.IsAny<string>(), It.IsAny<string>()))
        .Returns(masterData);

    var sut = GetTestableOrderServiceBase();

    // Act
    var result = sut.CallParseOrder(order, campaign, "tenant", useMapping: true);

    // Assert
    result.CustomerInfo.StreetType.Should().Be(expectedStreetType, because);
    result.CustomerInfo.Occupation.Should().Be(expectedOccupation, because);
    result.CustomerInfo.Gender.Should().Be(expectedGender, because);
    result.CustomerInfo.Nationality.Should().Be(expectedNationality, because);
}
