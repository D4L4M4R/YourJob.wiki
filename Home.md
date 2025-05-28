using Ald.Omega.Dispatcher.Domain.Enums;
using AutoFixture;
using FluentValidation;
using Omega.Business.Enums;
using Omega.Business.Models.Order;
using Omega.Business.Partner.Models.Order;
using System;
using System.Collections.Generic;
using System.Linq;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.PartnerOrder.Tests
{
    public class InsertPartnerOrderCommandValidatorTests
    {
        private readonly InsertPartnerOrderCommandValidator _validator = new();
        private readonly Fixture _fixture = new();

        [Fact]
        public void Validate_AllFieldsCorrect_ShouldPass()
        {
            // Arrange
            var partnerOrder = _fixture.Build<PartnerOrderModel>()
                .With(x => x.OrderStatus, "CREATED")
                .With(x => x.PurchaseDate, DateTime.UtcNow)
                .With(x => x.CountrySource, "ES")
                .With(x => x.MarketplaceOrderId, "order123")
                .With(x => x.Owner, "owner")
                .With(x => x.CampaignId, "camp123")
                .With(x => x.Pricing, new PartnerPricingModel())
                .With(x => x.CustomerInfo, new PartnerCustomerInformationModel
                {
                    Email = "test@example.com",
                    Province = "Madrid",
                    StateOrRegion = "Madrid",
                    City = "Madrid",
                    PostalCode = "28001",
                    Nationality = "ES",
                    StreetType = "Calle",
                    StreetName = "Gran Via"
                })
                .With(x => x.CustomAttributes, new List<PartnerCustomAttributeModel>
                {
                    new() { Key = "CodCot", Value = "1" },
                    new() { Key = "VersionCot", Value = "2" }
                })
                .Create();

            var command = new InsertPartnerOrderCommand(partnerOrder, MarketplaceEnum.LDA.MarketplaceId);

            // Act
            var result = _validator.Validate(command);

            // Assert
            Assert.True(result.IsValid);
        }

        [Fact]
        public void Validate_NullPartnerOrder_ShouldFail()
        {
            // Arrange
            var command = new InsertPartnerOrderCommand(null, "ANY");

            // Act
            var result = _validator.Validate(command);

            // Assert
            Assert.False(result.IsValid);
            Assert.Contains(result.Errors, e => e.ErrorCode == "PartnerOrder");
        }

        [Fact]
        public void Validate_InvalidOrderStatus_ShouldFail()
        {
            // Arrange
            var partnerOrder = _fixture.Build<PartnerOrderModel>()
                .With(x => x.OrderStatus, "INVALID_STATUS")
                .With(x => x.PurchaseDate, DateTime.UtcNow)
                .With(x => x.Pricing, new PartnerPricingModel())
                .Create();

            var command = new InsertPartnerOrderCommand(partnerOrder, "OTHER");

            // Act
            var result = _validator.Validate(command);

            // Assert
            Assert.False(result.IsValid);
            Assert.Contains(result.Errors, e => e.ErrorCode == "OrderStatus");
        }

        [Fact]
        public void Validate_MissingRequiredFields_ShouldFail()
        {
            // Arrange
            var partnerOrder = _fixture.Build<PartnerOrderModel>()
                .With(x => x.PurchaseDate, DateTime.MinValue)
                .With(x => x.OrderStatus, "CREATED")
                .With(x => x.Pricing, null as PartnerPricingModel)
                .With(x => x.CountrySource, "")
                .With(x => x.MarketplaceOrderId, "")
                .With(x => x.Owner, "")
                .With(x => x.CampaignId, "")
                .Create();

            var command = new InsertPartnerOrderCommand(partnerOrder, "");

            // Act
            var result = _validator.Validate(command);

            // Assert
            Assert.False(result.IsValid);
            Assert.Contains(result.Errors, e => e.ErrorCode == "MarketplaceId");
            Assert.Contains(result.Errors, e => e.ErrorCode == "CampaignId");
            Assert.Contains(result.Errors, e => e.ErrorCode == "Pricing");
            Assert.Contains(result.Errors, e => e.ErrorCode == "PurchaseDate");
        }

        [Fact]
        public void Validate_NonLDAMarketplace_ShouldNotApplyLDARules()
        {
            // Arrange
            var partnerOrder = _fixture.Build<PartnerOrderModel>()
                .With(x => x.OrderStatus, "CREATED")
                .With(x => x.PurchaseDate, DateTime.UtcNow)
                .With(x => x.Pricing, new PartnerPricingModel())
                .With(x => x.CustomerInfo, new PartnerCustomerInformationModel { Email = "test@example.com" })
                .With(x => x.CustomAttributes, new List<PartnerCustomAttributeModel>())
                .Create();

            var command = new InsertPartnerOrderCommand(partnerOrder, "OTHER");

            // Act
            var result = _validator.Validate(command);

            // Assert
            Assert.True(result.IsValid);
        }

        [Fact]
        public void Validate_LDAMissingCodCotOrVersionCot_ShouldFail()
        {
            // Arrange
            var partnerOrder = _fixture.Build<PartnerOrderModel>()
                .With(x => x.OrderStatus, "CREATED")
                .With(x => x.PurchaseDate, DateTime.UtcNow)
                .With(x => x.Pricing, new PartnerPricingModel())
                .With(x => x.CustomerInfo, new PartnerCustomerInformationModel
                {
                    Email = "test@example.com",
                    Province = "Madrid",
                    StateOrRegion = "Madrid",
                    City = "Madrid",
                    PostalCode = "28001",
                    Nationality = "ES",
                    StreetType = "Calle",
                    StreetName = "Gran Via"
                })
                .With(x => x.CustomAttributes, new List<PartnerCustomAttributeModel>
                {
                    new() { Key = "CodCot", Value = "1" } // Falta VersionCot
                })
                .Create();

            var command = new InsertPartnerOrderCommand(partnerOrder, MarketplaceEnum.LDA.MarketplaceId);

            // Act
            var result = _validator.Validate(command);

            // Assert
            Assert.False(result.IsValid);
            Assert.Contains(result.Errors, e => e.ErrorCode == "CustomAttributes");
        }
    }
}
