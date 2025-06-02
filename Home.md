[Fact]
        public void ChangeOrderStatusPartner_ShouldReturnExpectedResult()
        {
            var order = new OrderPartnerPatchCommand { Id = 1 };
            _orderRepository.Setup(r => r.ChangeOrderStatusPartner(order)).Returns(true);

            var result = _service.ChangeOrderStatusPartner(order);

            result.Should().BeTrue();
        }

        [Fact]
        public void ChangeOrderStatusPartner_ShouldLogAndThrowException()
        {
            var order = new OrderPartnerPatchCommand { Id = 1 };
            _orderRepository.Setup(r => r.ChangeOrderStatusPartner(order)).Throws(new Exception("DB error"));

            Action act = () => _service.ChangeOrderStatusPartner(order);

            act.Should().Throw<Exception>().WithMessage("DB error");
            _plasmaLogger.Verify(p => p.WriteLog(order.Id.ToString(), LogCodes.Error, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
        }

        [Fact]
        public void FillOrderPatchDataBase_WithPartnerPatchCommand_ShouldReturnFilledOrder()
        {
            var command = new OrderPartnerPatchCommand { OrderStatus = "Completed", InsuranceReference = "XYZ" };
            var order = new OrderSQL();

            var result = _service.FillOrderPatchDataBase(command, order);

            result.OrderStatus.Should().Be(command.OrderStatus);
            result.InsuranceReference.Should().Be(command.InsuranceReference);
        }

        [Fact]
        public void SendOrderResultsToBus_ShouldExecuteSuccessfully()
        {
            var order = new OrderSQL { Id = 10 };
            _orderBusService.Setup(x => x.SendOrderResults(order)).Returns(Task.CompletedTask);

            Func<Task> act = async () => await _service.SendOrderResultsToBus(order);

            act.Should().NotThrowAsync();
        }

        [Fact]
        public void SendOrderResultsToBus_ShouldLogAndThrowException()
        {
            var order = new OrderSQL { Id = 10 };
            _orderBusService.Setup(x => x.SendOrderResults(order)).ThrowsAsync(new Exception("Bus error"));

            Func<Task> act = async () => await _service.SendOrderResultsToBus(order);

            act.Should().ThrowAsync<Exception>().WithMessage("Bus error");
            _plasmaLogger.Verify(p => p.WriteLog(order.Id.ToString(), LogCodes.Error, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldReturnExpectedValue()
        {
            var command = new OrderPartnerPatchCommand { Id = 1 };
            _orderRepository.Setup(x => x.DeliverPartnerOrder(command)).Returns(true);

            var result = _service.DeliverPartnerOrder(command);

            result.Should().BeTrue();
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldLogAndThrowException()
        {
            var command = new OrderPartnerPatchCommand { Id = 1 };
            _orderRepository.Setup(x => x.DeliverPartnerOrder(command)).Throws(new Exception("Delivery error"));

            Action act = () => _service.DeliverPartnerOrder(command);

            act.Should().Throw<Exception>().WithMessage("Delivery error");
            _plasmaLogger.Verify(p => p.WriteLog(command.Id.ToString(), LogCodes.Error, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
        }