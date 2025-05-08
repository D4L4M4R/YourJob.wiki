[Fact]
public async Task ProcessOrderPartnerAsync_WhenSuccess_ReturnsOrderResponse()
{
    // Arrange
    var order = new OrderDocument
    {
        MarketplaceOrderId = "ABC123",
        CountrySource = "ES"
    };

    var campaign = new CampaignDocument
    {
        CountrySource = "ES",
        CountrySourceParsed = "ES",
        MarketplaceId = "MKP1"
    };

    var partnerOrderModel = new PartnerOrderModel();
    var response = new PartnerOrderResponseModel
    {
        FinalStock = 42
    };

    _ordersRepository.Setup(r => r.GetOrdersByMarketplaceId(It.IsAny<List<string>>(), It.IsAny<string>()))
                     .Returns(new List<OrderDocument>());

    _mapper.Setup(m => m.Map<PartnerOrderModel>(order)).Returns(partnerOrderModel);

    _omegaServiceCommunicator
        .Setup(o => o.SendOrderToOmegaAPI(It.IsAny<PartnerOrderModel>()))
        .ReturnsAsync(response);

    _campaignCosmosRepository
        .Setup(c => c.UpdateCampaignStock(campaign, response.FinalStock))
        .Returns(Task.CompletedTask);

    _masterDataService.Setup(x => x.MapDataBetweenTenants("tenant1", "ES"))
                      .Returns(new MappingDictionary("tenant1", "ES", new List<MappingDictionary.MappingValue>()));

    var sut = new TestableOrderServiceBase(
        _serviceSettings.Object,
        _partnerSettings,
        _logService.Object,
        _mapper.Object,
        _ordersRepository.Object,
        _campaignCosmosRepository.Object,
        _omegaServiceCommunicator.Object,
        _partnerService.Object,
        _masterDataService.Object
    );

    // Act
    var result = await sut.CallProcessOrderPartnerAsync(order, campaign, "tenant1");

    // Assert
    result.Should().Be(response);

    _omegaServiceCommunicator.Verify(x => x.SendOrderToOmegaAPI(It.IsAny<PartnerOrderModel>()), Times.Once);
    _campaignCosmosRepository.Verify(x => x.UpdateCampaignStock(campaign, response.FinalStock), Times.Once);
}
