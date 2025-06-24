[Fact]
public void ListOrderToCompleteDetails_WithOrders_ShouldReturnExpected()
{
    int stock = 1; // Añadimos 1 producto
    int campaignId = 99;
    int campaignParentId = 900;
    int countryDelegationId = 1;
    int campaignGroupId = 1;
    var campaignStatus = CampaignStatus.Created;
    var publicationStatus = CampaignMarketplaceStatus.Published;

    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    // Inicializa datos válidos
    (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId, countryDelegationId, campaignGroupId, campaignParentId);
    context.SaveChanges();

    var repo = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);

    // Forzamos OrderHeader y Order para que cumplan la condición B
    var orderHeader = context.OrderHeaders.First();
    var order = context.Orders.First();

    orderHeader.OrderStatus = OrderHeaderStatus.Processed.ToString(); // "Processed"
    order.OrderStatus = OrderStatusEnum.PreProcessed.ToString();      // "PreProcessed"

    context.OrderHeaders.Update(orderHeader);
    context.Orders.Update(order);
    context.SaveChanges();

    // Act
    var result = repo.ListOrderToCompleteDetailsWithContext(context);

    // Assert
    result.Should().NotBeNull();
    result.Should().ContainSingle();
    result.First().MarketplaceOrderId.Should().Be(orderHeader.AmazonOrderId);
}
