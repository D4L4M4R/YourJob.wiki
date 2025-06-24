[Fact]
public void ListOrderToCompleteDetails_WithOrders_ShouldReturnExpected()
{
    int stock = 0; // fuerza la condición de oh.Orders.Count() == 0
    int campaignId = 99;
    int campaignParentId = 900;
    int countryDelegationId = 1;
    int campaignGroupId = 1;
    var campaignStatus = CampaignStatus.Created;
    var publicationStatus = CampaignMarketplaceStatus.Published;

    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId, countryDelegationId, campaignGroupId, campaignParentId);

    context.SaveChanges();

    var repo = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);
    var orderHeader = context.OrderHeaders.First();
    orderHeader.OrderStatus = OrderStatusEnum.Processed.ToString(); // cumple la condición
    context.OrderHeaders.Update(orderHeader);
    context.SaveChanges();

    var result = repo.ListOrderToCompleteDetailsWithContext(context);

    result.Should().NotBeNull();
    result.Should().ContainSingle();
    result.First().MarketplaceOrderId.Should().Be(orderHeader.AmazonOrderId);
}


[Fact]
public void GetByMarketplaceOrderId_WithOrders_ShouldReturnExpected()
{
    int stock = 1;
    int campaignId = 99;
    int campaignParentId = 900;
    int countryDelegationId = 1;
    int campaignGroupId = 1;
    var campaignStatus = CampaignStatus.Created;
    var publicationStatus = CampaignMarketplaceStatus.Published;

    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId, countryDelegationId, campaignGroupId, campaignParentId);

    context.SaveChanges();

    var repo = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);
    var orderHeader = context.OrderHeaders.First();
    var amazonOrderId = "ORDER123";
    orderHeader.AmazonOrderId = amazonOrderId;
    context.OrderHeaders.Update(orderHeader);
    context.SaveChanges();

    var result = repo.GetByMarketplaceOrderIdWithContext(context, amazonOrderId);

    result.Should().NotBeNull();
    result.Id.Should().Be(orderHeader.Id);
}


[Fact]
public void ExistsByMarketplaceOrderId_WithOrders_ShouldReturnExpected()
{
    int stock = 1;
    int campaignId = 99;
    int campaignParentId = 900;
    int countryDelegationId = 1;
    int campaignGroupId = 1;
    var campaignStatus = CampaignStatus.Created;
    var publicationStatus = CampaignMarketplaceStatus.Published;

    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId, countryDelegationId, campaignGroupId, campaignParentId);

    context.SaveChanges();

    var repo = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);
    var orderHeader = context.OrderHeaders.First();
    var order = context.Orders.First();

    var amazonOrderId = "ORDER123";
    orderHeader.AmazonOrderId = amazonOrderId;
    order.AmazonItemOrderId = amazonOrderId;
    context.OrderHeaders.Update(orderHeader);
    context.Orders.Update(order);
    context.SaveChanges();

    var result = repo.ExistsByMarketplaceOrderIdWithContext(context, amazonOrderId, orderHeader.CountryDelegation.Id);

    result.Should().BeTrue();
}
