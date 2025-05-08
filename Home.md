[Fact]
public async Task ProcessOrderPartnerAsync_WhenSuccessful_ReturnsResponse()
{
    // Arrange
    var order = new OrderDocument { MarketplaceOrderId = "OID", CountrySource = "ES" };
    var campaign = new CampaignDocument
    {
        CountrySource = "ES",
        CountrySourceParsed = "ES",
        MarketplaceId = "MKP1"
    };
    var response = new PartnerOrderResponseModel { FinalStock = 10 };
    var partnerOrder = new PartnerOrderModel
    {
        CustomerInfo = new Omega.Business.Partner.Models.Customer.CustomerModel()
    };

    var service = new Mock<TestableOrderServiceBase>(_serviceSettings.Object,
        _partnerSettings,
        _logService.Object,
        _mapper.Object,
        _ordersRepository.Object,
        _campaignCosmosRepository.Object,
        _omegaServiceCommunicator.Object,
        _masterDataService.Object,
        _partnerService.Object)
    { CallBase = true };

    service.Setup(s => s.CreateOrderInternally(order)).Returns(order);

    _mapper.Setup(m => m.Map<PartnerOrderModel>(order)).Returns(partnerOrder);

    _omegaServiceCommunicator
        .Setup(c => c.SendOrderToOmegaAPI(partnerOrder))
        .ReturnsAsync(response);

    _campaignCosmosRepository
        .Setup(r => r.UpdateCampaignStock(campaign, 10))
        .ReturnsAsync(new CampaignDocument());

    // Act
    var result = await service.Object.ProcessOrderPartnerAsync(order, campaign, "tenant");

    // Assert
    result.Should().BeSameAs(response);
    _omegaServiceCommunicator.Verify(c => c.SendOrderToOmegaAPI(partnerOrder), Times.Once);
    _campaignCosmosRepository.Verify(r => r.UpdateCampaignStock(campaign, 10), Times.Once);
}
