Ahora el test está así:


        [Fact]
        public async Task ProcessResultAsync_ShouldProcessSuccessfully()
        {
            // ARRANGE
            var orderHeaders = OrderHeaderToReadCustomizedInfoFactory.NewListOrderHeaderToReadCustomizedInfo();
			orderHeaders.First().OrderStatus = OrderHeaderStatus.Processed.ToString();
            var order = orderHeaders.First().Orders.First();
			
			_readBuyerCustomizedInfo.Object.orderCustomizedFiles = new Dictionary<string, string>
			{
				{ order.OmegaId, "{}" }
			};

            _readBuyerCustomizedInfo.Object.orderHeaderSQLs = orderHeaders;

            _orderRepository
                .Setup(x => x.UpdateOrderHeaderStatus(It.IsAny<OrderHeaderToReadCustomizedInfo>()))
				.Returns(true);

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

He cambiado al inicio de la clase la variable _serviceSettings por:

protected readonly Mock<IOptions<ServiceSettings>> _serviceSettings;

en el constructor la inicializo así:

_serviceSettings = new Mock<IOptions<ServiceSettings>>();

y se la paso al constructor de _readBuyerCustomizedInfo así:

_readBuyerCustomizedInfo = new Mock<ReadBuyerCustomizedInfo>(_serviceSettings.Object, _countryDelegationRepository.Object, _orderRepository.Object, _plasmaLogger.Object, _customizationService.Object, _serviceBusMessageRepository.Object, _ownerRepository.Object, _clientFactory.Object, _topicSender.Object)
{
	CallBase = true
};

Pero cuando el método ProcessResultAsync llama a SendBusMessage al final del todo, en la línea:

if (_serviceSettings.Value.SendServiceBusMessage)

está dando este error porque Value es nulo:

Message: 
  System.NullReferenceException : Object reference not set to an instance of an object.


Este es el método SendBusMessage:

private async Task SendBusMessage(List<ProcessBusBase> busOrders, int? countryDelegationId)
{
	Response response = null;
	bool correcto = false;

	//Send service bus messages
	if (busOrders?.Count > 0)
	{
		foreach (var bo in busOrders)
		{
            if (bo == null)
            {
                WriteLogHelper($"Warning bo null. CountryDelegation {countryDelegationId}", LogCodes.Error, bo.Locale);
                continue;
            }
			OrderMessage busOrder = (bo.BusEntity as OrderMessage);
            if (_serviceSettings.Value.SendServiceBusMessage)
            {
                try
                {
                    response = await serviceBusGeneric.SendGenericMessageAsync(bo.Locale, busOrder);
                }
                catch (Exception ex)
                {
                    WriteLogHelper($"Error Send Order to service bus. ReadBuyerCustomizedInfo. Locale {bo.Locale} Mk orderId {busOrder?.MarketplaceOrderId}", LogCodes.Error, bo.Locale, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    correcto = false;
                }
            }
            else
            {
                response = new Response() { result = true, message = bo.Locale, messageBody = JsonConvert.SerializeObject(busOrder), messageId = bo.Locale+"_"+Guid.NewGuid().ToString() };
            }
            correcto = response.result;						
			if (correcto)
			{
				try
				{
                    if (response != null)
                    {
                        var serviceBusMessageData = new ServiceBusMessageData(countryDelegationId.HasValue ? countryDelegationId.Value : 0,
                            EntityTypeEnum.Order,
                            busOrder.OrderId,
                            response.messageId,
                            response.messageBody,
                            DateTime.Now.ToUniversalTime());
                        
                        await _serviceBusMessageRepository.AddNewServiceBusMessageDataAsync(serviceBusMessageData);
                    }
				}
                catch (Exception ex)
                {
                    correcto = false;
                    WriteLogHelper($"Error: Saving SB message in SQL. OrderId {busOrder.MarketplaceOrderId}", LogCodes.Error, bo.Locale,exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				}
                if (correcto)
                {
                    WriteLogHelper($"Order sent to service bus. ORDER DETAIL. ReadBuyerCustomizedInfo. Locale {bo.Locale} Mk orderId {busOrder?.MarketplaceOrderId}", LogCodes.OrderSentToCountry, bo.Locale);
                }
			}
		}
	}
}