// Tests añadidos siguiendo el estilo de OrderServicePatchActions_L0.cs

using Ald.Omega.Dispatcher.Application.Orders;
using AutoMapper;
using FluentAssertions;
using Microsoft.Extensions.Logging;
using Moq;
using Omega.Business.Models.Order;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OrdersRepository;
using RepositorySQLServer.Repositories.Interfaces;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    public partial class OrderServicePatchActions_L0
    {
        [Fact]
        public async Task HandleModifiedFields_ShouldUpdateFields()
        {
            // Arrange
            var originalOrder = new Order { PartnerBrand = "BrandA", PartnerLogo = "LogoA" };
            var command = new OrderPartnerPatchCommand { PartnerBrand = "BrandB", PartnerLogo = "LogoB" };
            var orderService = GetDefaultOrderService();

            // Act
            orderService.Object.HandleModifiedFields(originalOrder, command);

            // Assert
            originalOrder.PartnerBrand.Should().Be("BrandB");
            originalOrder.PartnerLogo.Should().Be("LogoB");
        }

        [Fact]
        public async Task PendingSignature_ShouldSetStatus()
        {
            var order = new Order();
            var orderService = GetDefaultOrderService();

            orderService.Object.PendingSignature(order);

            order.Status.Should().Be("PendingSignature");
        }

        [Fact]
        public async Task ChangeOrderStatusMarketplace_ShouldSetStatusAndTimestamp()
        {
            var order = new Order();
            var orderService = GetDefaultOrderService();

            orderService.Object.ChangeOrderStatusMarketplace(order, "Confirmed", true);

            order.StatusMarketplace.Should().Be("Confirmed");
            order.StatusMarketplaceTimestamp.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(2));
        }

        [Fact]
        public async Task ChangeOrderStatusPartner_ShouldSetStatusAndTimestamp()
        {
            var order = new Order();
            var orderService = GetDefaultOrderService();

            orderService.Object.ChangeOrderStatusPartner(order, "Confirmed");

            order.StatusPartner.Should().Be("Confirmed");
            order.StatusPartnerTimestamp.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(2));
        }

        [Fact]
        public async Task FillOrderPatchDataBase_ShouldUpdateData()
        {
            var order = new Order();
            var command = new OrderPartnerPatchCommand { PartnerBrand = "B", PartnerLogo = "L" };
            var orderService = GetDefaultOrderService();

            orderService.Object.FillOrderPatchDataBase(order, command);

            order.PartnerBrand.Should().Be("B");
            order.PartnerLogo.Should().Be("L");
        }

        [Fact]
        public async Task SendOrderResultsToBus_ShouldLogSuccessfully()
        {
            var loggerMock = new Mock<ILogger<OrderService>>();
            var service = GetDefaultOrderService(loggerMock: loggerMock);
            var order = new Order { Id = "orderId" };

            await service.Object.SendOrderResultsToBus(order);

            loggerMock.Verify(
                x => x.Log(
                    It.Is<LogLevel>(l => l == LogLevel.Information),
                    It.IsAny<EventId>(),
                    It.Is<It.IsAnyType>((o, t) => o.ToString().Contains("Order result sent")),
                    It.IsAny<Exception>(),
                    (Func<It.IsAnyType, Exception, string>)It.IsAny<object>()
                ), Times.Once);
        }

        [Fact]
        public async Task DeliverPartnerOrder_ShouldSetDeliveryFlag()
        {
            var order = new Order();
            var orderService = GetDefaultOrderService();

            orderService.Object.DeliverPartnerOrder(order);

            order.DeliveredToPartner.Should().BeTrue();
            order.DeliveryToPartnerTimestamp.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(2));
        }
    }
}
