[Fact]
public void ParseOrder_WhenCustomerInfoIsNull_SetsOwnerAndCountrySource()
{
    // Arrange
    var orderModel = new PartnerOrderModel
    {
        CustomerInfo = null
    };

    var campaign = new CampaignDocument
    {
        CountrySource = "IT",
        CountrySourceParsed = "IT"
    };

    var sut = new TestableOrderServiceBase();

    // Act
    var result = sut.InvokeParseOrder(orderModel, campaign, "tenant", useMapping: true);

    // Assert
    result.Owner.Should().Be("IT");
    result.CountrySource.Should().Be("IT");
    result.CustomerInfo.Should().BeNull(); // No se modifica ni inicializa CustomerInfo
}
