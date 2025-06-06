[Fact]
public async Task ProcessResultAsync_ShouldProcessSuccessfully()
{
    // ARRANGE
    var orderHeaders = OrderHeaderToReadCustomizedInfoFactory.NewListOrderHeaderToReadCustomizedInfo();
    var order = orderHeaders.First().Orders.First();

    order.OptionValue = "1";
    order.PriceDeltaValue = 45;
    order.Currency = null;

    _readBuyerCustomizedInfo.Object.orderCustomizedFiles = new Dictionary<string, string>
    {
        { order.OmegaId, "{}" }
    };

    _readBuyerCustomizedInfo.Object.orderHeaderSQLs = orderHeaders;

    _customizationService
        .Setup(x => x.GetPricingGroups(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<DateTime>(), It.IsAny<string>()))
        .Returns(new List<PricingGroupSQL>
        {
            new PricingGroupSQL
            {
                OptionValue = "1",
                TermInMonths = 36,
                YearKms = 15000,
                PricingId = "PRICING123"
            }
        });

    _orderRepository
        .Setup(x => x.UpdateOrderHeaderStatus(It.IsAny<OrderHeaderToReadCustomizedInfo>()))
        .Verifiable();

    // ACT
    var result = await _readBuyerCustomizedInfo.Object.ProcessResultAsync();

    // ASSERT
    result.Should().BeTrue();
    order.OrderStatus.Should().Be(OrderStatusEnum.Processed.ToString());
    order.PricingId.Should().Be("PRICING123");
    order.TermInMonths.Should().Be(36);
    order.YearKms.Should().Be(15000);
    order.Currency.Should().Be("€");
    _orderRepository.Verify(x => x.UpdateOrderHeaderStatus(It.IsAny<OrderHeaderToReadCustomizedInfo>()), Times.Once);
}
