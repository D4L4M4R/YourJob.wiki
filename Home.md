[Fact]
public async Task CreateOrder_WhenMarketplaceIdIsEmpty_SetsMarketplaceIdFromCampaign()
{
    // Arrange
    var command = OrderFactory.GetValidOrderCommand("ALDFLEX");
    command.MarketplaceId = "";

    var campaign = OrderFactory.GetCampaignOrder();
    campaign.MarketplaceId = "SET_MP";

    var partner = new PartnerDocument { Code = "SET_MP", Tenant = "tenant" };
    var order = OrderFactory.GetOrderDocument();
    order.Sync = true;

    mockCampaignRepository.Setup(x => x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource)).Returns(campaign);
    mockValidatorOrder.Setup(x => x.Validate(command)).Returns(new ValidationResult());
    mockPartnerService.Setup(x => x.GetPartnerByCode("SET_MP")).Returns(partner);
    mockCommandMapper.Setup(x => x.ToOrderCommand(command, campaign.CountrySource)).Returns(order);
    mockOmegaServiceCommunicator.Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), null, null, false)).Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    var result = await sut.CreateOrder(command);

    // Assert
    result.Should().NotBeNull();
    command.MarketplaceId.Should().Be("SET_MP");
}
