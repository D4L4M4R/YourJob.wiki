He creado estos dos tests que pasan correctamente:

        [Fact]
        public void ChangeOrderStatusMarketplace_WithOutOfStockException_ShouldThrowOutOfStockExceptionAndLog()
        {
            //Arrange             
            string stockWarning = string.Empty;
            var order = FillOrderSQL(partnerType: false);
            var service = CreateDefaultServices();
            _orderRepository.Setup(x => x.ManageChangeOrderStatus(It.IsAny<OrderPatchBase>(), out It.Ref<string>.IsAny, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>()))
                .Throws(new OutOfStockException("Stock error"));

            //Act
            Action act = () => service.Object.ChangeOrderStatusMarketplace(FillOrder(order));

            //Assert
            act.Should().Throw<OutOfStockException>();
            _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
        }

        [Fact]
        public void ChangeOrderStatusMarketplace_WithException_ShouldThrowAndLog()
        {
            //Arrange             
            string stockWarning = string.Empty;
            var order = FillOrderSQL(partnerType: false);
            var service = CreateDefaultServices();
            _orderRepository.Setup(x => x.ManageChangeOrderStatus(It.IsAny<OrderPatchBase>(), out It.Ref<string>.IsAny, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>()))
                .Throws(new Exception("Generic error"));

            //Act
            var result = service.Object.ChangeOrderStatusMarketplace(FillOrder(order));

            //Assert
            result.Should().NotBeNull();
            _plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
        }

Necesito cubrir también las siguientes funciones:

ChangeOrderStatusPartner
FillOrderPatchDataBase with OrderPartnerPatchCommand type
SendOrderResultsToBus
DeliverPartnerOrder

y en los que lancen excepciones, también necesito casos para cubrirlos, igual que en los dos tests que te he pasado ahora