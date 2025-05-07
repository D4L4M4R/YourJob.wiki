[Fact]
public async Task CreateOrder_Booking_WhenSyncIsFalse_CallsCreateOrderInternallyAndReturnsNull()
{
    // Arrange
    var command = OrderFactory.GetValidBookingCommand("ALDFLEX");
    var campaign = OrderFactory.GetCampaignOrder();
    var partner = new PartnerDocument { Code = "partner1", Tenant = "tenant1", IsSync = false };

    var order = OrderFactory.GetOrderDocument();
    order.Sync = false;

    mockCampaignRepository.Setup(x => x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource)).Returns(campaign);
    mockValidator.Setup(x => x.Validate(command)).Returns(new ValidationResult());
    mockPartnerService.Setup(x => x.GetPartnerByCode(command.MarketplaceId)).Returns(partner);
    mockCommandMapper.Setup(x => x.ToBookingCommand(command, It.IsAny<PartnerCommandInfo>())).Returns(order);

    var service = new Mock<OrderService>(
        mockServiceSettings.Object,
        mockPartnerSettings.Object,
        mockLogger.Object,
        mockMapper.Object,
        mockOrdersRepository.Object,
        mockCampaignRepository.Object,
        mockOmegaServiceCommunicator.Object,
        mockMasterDataService.Object,
        mockPartnerService.Object,
        mockCommandMapper.Object,
        mockValidator.Object,
        mockValidatorOrder.Object,
        mockMediator.Object)
    {
        CallBase = true
    };

    service.Setup(x => x.CreateOrderInternally(order)).Returns(order);

    // Act
    var result = await service.Object.CreateOrder(command);

    // Assert
    result.Should().BeNull();
    service.Verify(x => x.CreateOrderInternally(order), Times.Once);
}
