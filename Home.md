using FluentAssertions;
using Omega.Business.Models.Order;
using Omega.Business.Partner.Models.Order;
using System;
using System.Collections.Generic;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.PartnerOrder.Tests
{
    public class PartnerOrderServiceTests
    {
        private readonly PartnerOrderService _service = new();

        private PartnerOrderModel FillPartnerOrderModel()
        {
            return new PartnerOrderModel
            {
                Id = "ORDER123",
                OrderStatus = "CREATED",
                PurchaseDate = DateTime.UtcNow,
                CountrySource = "ES",
                MarketplaceOrderId = "MKT123",
                Owner = "owner",
                CampaignId = "CAMP456",
                Pricing = new PartnerPricingModel()
            };
        }

        [Fact]
        public void MapOrderFromPartnerOrder_ValidCommand_ShouldMapBasicFieldsCorrectly()
        {
            // Arrange
            var partnerOrder = FillPartnerOrderModel();
            var command = new InsertPartnerOrderCommand(partnerOrder, "Amazon");

            // Act
            var result = _service.MapOrderFromPartnerOrder(command);

            // Assert
            result.Should().NotBeNull();
            result.Id.Should().Be("ORDER123");
            result.OrderStatus.Should().Be("CREATED");
            result.PurchaseDate.Should().Be(partnerOrder.PurchaseDate);
            result.CountrySource.Should().Be("ES");
            result.MarketplaceOrderId.Should().Be("MKT123");
            result.Owner.Should().Be("owner");
            result.CampaignId.Should().Be("CAMP456");
        }

        [Fact]
        public void MapOrderFromPartnerOrder_NullCustomerInfo_ShouldHandleGracefully()
        {
            // Arrange
            var partnerOrder = FillPartnerOrderModel();
            partnerOrder.CustomerInfo = null;
            var command = new InsertPartnerOrderCommand(partnerOrder, "eBay");

            // Act
            var result = _service.MapOrderFromPartnerOrder(command);

            // Assert
            result.CustomerEmail.Should().BeNull();
            result.CustomerProvince.Should().BeNull();
        }

        [Fact]
        public void MapOrderFromPartnerOrder_WithReturnInfo_ShouldMapReturnData()
        {
            // Arrange
            var partnerOrder = FillPartnerOrderModel();
            partnerOrder.ReturnInformation = new ReturnInfoModel
            {
                Address1 = "Address 1",
                City = "Madrid",
                PostCode = "28001"
            };
            var command = new InsertPartnerOrderCommand(partnerOrder, "FNAC");

            // Act
            var result = _service.MapOrderFromPartnerOrder(command);

            // Assert
            result.ReturnAddress1.Should().Be("Address 1");
            result.ReturnCity.Should().Be("Madrid");
            result.ReturnPostCode.Should().Be("28001");
        }

        [Fact]
        public void MapOrderFromPartnerOrder_WithCustomAttributes_ShouldMapKnownKeys()
        {
            // Arrange
            var partnerOrder = FillPartnerOrderModel();
            partnerOrder.CustomAttributes = new List<PartnerCustomAttributeModel>
            {
                new() { Key = "CodCot", Value = "COD123" },
                new() { Key = "VersionCot", Value = "V1" },
            };
            var command = new InsertPartnerOrderCommand(partnerOrder, "LDA");

            // Act
            var result = _service.MapOrderFromPartnerOrder(command);

            // Assert
            result.CodCot.Should().Be("COD123");
            result.VersionCot.Should().Be("V1");
        }
    }
}
