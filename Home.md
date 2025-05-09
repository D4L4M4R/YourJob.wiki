public class TestableOrderServiceBase : OrderServiceBase
{
    private bool? _overrideExists;

    public TestableOrderServiceBase(
        IOptions<ServiceSettings> serviceSettings,
        IOptions<PartnerSettings> partnerSettings,
        IPlasmaLogger logService,
        IMapper mapper,
        IOrdersCosmosRepository ordersRepository,
        ICampaignCosmosRepository campaignCosmosRepository,
        IOmegaServiceCommunicator omegaServiceCommunicator,
        IPartnerService partnerService,
        IMasterDataService masterDataService)
        : base(serviceSettings, partnerSettings, logService, mapper, ordersRepository, campaignCosmosRepository, omegaServiceCommunicator, partnerService, masterDataService)
    {
    }

    public OrderDocument CallCreateOrderInternally(OrderDocument order)
        => base.CreateOrderInternally(order);

    public void OverrideCheckIfOrderExists(bool value)
    {
        _overrideExists = value;
    }

    protected override bool CheckIfOrderExists(OrderDocument orderModel)
    {
        // Solo si se ha sobreescrito explícitamente
        return _overrideExists ?? base.CheckIfOrderExists(orderModel);
    }
}



[Fact]
public void CreateOrderInternally_WhenOrderExists_ThrowsInvalidOperationException()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(true);

    // Act
    Action act = () => service.CallCreateOrderInternally(order);

    // Assert
    act.Should().Throw<InvalidOperationException>()
       .WithMessage($"*{order.MarketplaceOrderId}*");

    _ordersRepository.Verify(x => x.AddAsync(It.IsAny<OrderDocument>()), Times.Never);
}

[Fact]
public void CreateOrderInternally_WhenCosmosConflictException_LogsAndThrows()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();
    var ex = new CosmosException("conflict", HttpStatusCode.Conflict, 0, "", 0);

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(false);

    _ordersRepository.Setup(x => x.AddAsync(order)).Throws(ex);

    // Act
    Action act = () => service.CallCreateOrderInternally(order);

    // Assert
    act.Should().Throw<CosmosException>().Where(e => e.StatusCode == HttpStatusCode.Conflict);

    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.OrdersReceived,
        It.Is<string>(msg => msg.Contains(order.MarketplaceOrderId)),
        It.Is<string>(msg => msg.Contains("conflict"))));
}

[Fact]
public void CreateOrderInternally_WhenException_LogsAndThrows()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();
    var ex = new Exception("generic error");

    var service = GetTestableOrderServiceBase();
    service.OverrideCheckIfOrderExists(false);

    _ordersRepository.Setup(x => x.AddAsync(order)).Throws(ex);

    // Act
    Action act = () => service.CallCreateOrderInternally(order);

    // Assert
    act.Should().Throw<Exception>().WithMessage("generic error");

    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error storing the order")),
        It.Is<string>(msg => msg.Contains("generic error"))));
}
