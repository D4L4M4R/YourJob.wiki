Estoy intentando depurar este test:

        [Fact]
        public async Task SendOrderResultsToBus_ShouldCallRepositoryAndLog()
        {
            // Arrange
            var service = CreateDefaultServices();
            var order = new OrderSQL();
            List<ProcessBusBase> busOrders = new List<ProcessBusBase>()
            {
                new ProcessBusBase
                {
                    Locale = "ES",
                    BusEntity = new ErrorMessageBase { id = "112", ErrorDetail= "Detail of error" }
                },
                new ProcessBusBase
                {
                    Locale = "ES",
                    BusEntity = new ErrorMessageBase { id = "221", ErrorDetail= "Detail of error 2" }
                }
            };

            _serviceSettings.Value.SendServiceBusMessage = true;

            topicSender.Setup(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>())).ReturnsAsync(new Response());

            // Act
            await service.Object.SendOrderResultsToBus(busOrders, "ES", 1, 1);

            // Assert
            topicSender.Verify(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>()), Times.Once);
            _serviceBusMessageRepository.Verify(p => p.AddNewServiceBusMessageDataAsync(It.IsAny<ServiceBusMessageData>()), Times.Once);
        }

Contra este método:

        protected internal virtual async Task SendOrderResultsToBus(List<ProcessBusBase> busOrders, string owner, int id, int countryDelegationId)
        {
            foreach (var busc in busOrders)
            {
                //Send campaign to service bus
                OrderMessage busOrder = busc.BusEntity as OrderMessage;
                Response response = null;
                bool busResult = false;
                try
                {
                    if (_serviceSettings.Value.SendServiceBusMessage)
                    {
                        response = await serviceBusGeneric.SendGenericMessageAsync(busc.Locale, busOrder);
                    }
                    else
                    {
                        response = new Response() { result = true, message = busc.Locale, messageBody = JsonConvert.SerializeObject(busOrder), messageId = busc.Locale+"_"+Guid.NewGuid().ToString() };
                    }
                    busResult = response.result;
                }
                catch
                {
                    busResult = false;
                }
                if (!busResult)
                {
                    _plasmaLogger.WriteLog(null, null, errorDescription: $"{owner} - Error sending change order status to bus service with order id: {id}");
                }
                try
                {
                    var serviceBusMessageData = new ServiceBusMessageData(countryDelegationId,
                        EntityTypeEnum.Order,
                        busOrder.OrderId,
                        response.messageId,
                        response.messageBody,
                        DateTime.Now.ToUniversalTime());
                    
                    await _serviceBusMessageRepository.AddNewServiceBusMessageDataAsync(serviceBusMessageData);
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(id.ToString(), LogCodes.Error, string.Empty, $"Order sent to service bus. ChangeOrderStatus. Locale {busc.Locale} Mk orderId {busOrder?.MarketplaceOrderId}", CustomJsonConvert.SerializeObject(ex));
                }
            }
        }

Pero no consigo que entre en la función y siempre finaliza la ejecución con este mensaje:

Message: 
  Moq.MockException : 
  Expected invocation on the mock once, but was 0 times: x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>())
  
  Performed invocations:
  
     Mock<IServiceBusGeneric:1> (x):
     No invocations performed.