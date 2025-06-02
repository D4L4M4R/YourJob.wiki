[Fact]
        public async Task UpdateSQLCampaign_ShouldCallRepositoryWithMappedCampaign()
        {
            var command = new CampaignCommand();
            var campaign = new Campaign();

            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);
            _campaignRepository.Setup(r => r.UpdateCampaign(campaign)).Returns(Task.CompletedTask);

            await _service.UpdateSQLCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCampaign(campaign), Times.Once);
        }

        [Fact]
        public async Task UpdateCosmosCampaign_ShouldCallRepositoryWithMappedCampaign()
        {
            var command = new CampaignCommand();
            var campaign = new Campaign();

            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);
            _campaignRepository.Setup(r => r.UpdateCosmosCampaign(campaign)).Returns(Task.CompletedTask);

            await _service.UpdateCosmosCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCosmosCampaign(campaign), Times.Once);
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldReturnOkResult_WhenChangeStatusSucceeds()
        {
            var service = CreateDefaultServices();
            var command = FillOrder();

            _orderRepository.Setup(x => x.ManageChangeOrderStatus(
                It.IsAny<OrderPatchDeliveryData>(),
                out It.Ref<string>.IsAny,
                It.IsAny<OrderChangeInfo>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<OrderStatusEnum>())).Returns(true);

            var result = service.Object.DeliverPartnerOrder(command);

            result.ResultCode.Should().Be(ResultCodes.Ok);
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldReturnBadRequest_WhenChangeStatusFails()
        {
            var service = CreateDefaultServices();
            var command = FillOrder();

            _orderRepository.Setup(x => x.ManageChangeOrderStatus(
                It.IsAny<OrderPatchDeliveryData>(),
                out It.Ref<string>.IsAny,
                It.IsAny<OrderChangeInfo>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<OrderStatusEnum>())).Returns(false);

            var result = service.Object.DeliverPartnerOrder(command);

            result.ResultCode.Should().Be(ResultCodes.BadRequest);
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldThrowInitialStockException_WhenRaised()
        {
            var service = CreateDefaultServices();
            var command = FillOrder();

            _orderRepository.Setup(x => x.ManageChangeOrderStatus(
                It.IsAny<OrderPatchDeliveryData>(),
                out It.Ref<string>.IsAny,
                It.IsAny<OrderChangeInfo>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<OrderStatusEnum>())).Throws(new InitialStockException("stock error"));

            Assert.Throws<InitialStockException>(() => service.Object.DeliverPartnerOrder(command));
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldThrowOutOfStockException_WhenRaised()
        {
            var service = CreateDefaultServices();
            var command = FillOrder();

            _orderRepository.Setup(x => x.ManageChangeOrderStatus(
                It.IsAny<OrderPatchDeliveryData>(),
                out It.Ref<string>.IsAny,
                It.IsAny<OrderChangeInfo>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<OrderStatusEnum>())).Throws(new OutOfStockException("stock error"));

            Assert.Throws<OutOfStockException>(() => service.Object.DeliverPartnerOrder(command));
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldLogArgumentException_AndReturnBadRequest()
        {
            var service = CreateDefaultServices();
            var command = FillOrder();

            _orderRepository.Setup(x => x.ManageChangeOrderStatus(
                It.IsAny<OrderPatchDeliveryData>(),
                out It.Ref<string>.IsAny,
                It.IsAny<OrderChangeInfo>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<OrderStatusEnum>())).Throws(new ArgumentException("argument error"));

            var result = service.Object.DeliverPartnerOrder(command);

            result.ResultCode.Should().Be(ResultCodes.BadRequest);
        }

        [Fact]
        public void DeliverPartnerOrder_ShouldCatchGenericException_AndReturnInternalError()
        {
            var service = CreateDefaultServices();
            var command = FillOrder();

            _orderRepository.Setup(x => x.ManageChangeOrderStatus(
                It.IsAny<OrderPatchDeliveryData>(),
                out It.Ref<string>.IsAny,
                It.IsAny<OrderChangeInfo>(),
                It.IsAny<string>(),
                It.IsAny<string>(),
                It.IsAny<OrderStatusEnum>())).Throws(new Exception("unexpected error"));

            var result = service.Object.DeliverPartnerOrder(command);

            result.ResultCode.Should().Be(ResultCodes.InternalError);
        }