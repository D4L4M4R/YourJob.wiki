[Fact]
public void ParseOrder_WhenUseMappingIsFalse_SetsOwnerAndCountrySourceOnly()
{
    // Arrange
    var orderModel = new PartnerOrderModel
    {
        CustomerInfo = new PartnerOrderModel.CustomerData
        {
            Occupation = "engineer",
            StreetType = "AV",
            Gender = "M",
            Nationality = "ES"
        }
    };

    var campaign = new CampaignDocument
    {
        CountrySource = "FR",
        CountrySourceParsed = "FR"
    };

    var sut = new TestableOrderServiceBase();

    // Act
    var result = sut.InvokeParseOrder(orderModel, campaign, "tenant", useMapping: false);

    // Assert
    result.Owner.Should().Be("FR");
    result.CountrySource.Should().Be("FR");

    // CustomerInfo debería permanecer sin cambios porque no se hace mapeo
    result.CustomerInfo.StreetType.Should().Be("AV");
    result.CustomerInfo.Occupation.Should().Be("engineer");
    result.CustomerInfo.Gender.Should().Be("M");
    result.CustomerInfo.Nationality.Should().Be("ES");
}
