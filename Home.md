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
                    BusEntity = new OrderMessage(It.IsAny<Actions.OrderActions>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),
                                                 It.IsAny<DateTime>(), It.IsAny<DateTime>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(),
                                                 It.IsAny<int>(), It.IsAny<string>(),It.IsAny<double>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<double>(),
                                                 It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>())
                },
                new ProcessBusBase
                {
                    Locale = "ES",
                    BusEntity = new OrderMessage(It.IsAny<Actions.OrderActions>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),
                                                 It.IsAny<DateTime>(), It.IsAny<DateTime>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(),
                                                 It.IsAny<int>(), It.IsAny<string>(),It.IsAny<double>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<double>(),
                                                 It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>())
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