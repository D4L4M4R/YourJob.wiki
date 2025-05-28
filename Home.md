using System;
using System.Collections.Generic;
using Ald.Omega.Dispatcher.Application.PartnerOrder;
using Omega.Business.Enums;
using Omega.Business.Partner.Models.Order;
using Xunit;
using FluentValidation.TestHelper;

namespace Omega.Dispatcher.Tests.PartnerOrder
{
    public class InsertPartnerOrderCommandValidatorTests
    {
        private readonly InsertPartnerOrderCommandValidator _validator = new();

        // Arrange common valid PartnerOrder
        private static InsertPartnerOrderCommand CreateValidCommand()
        {
            return new InsertPartnerOrderCommand
            {
                MarketplaceId = MarketplaceEnum.LDA.MarketplaceId,
                PartnerOrder = new PartnerOrderModel
                {
                    Id = "order123",
                    OrderStatus = "Received",
                    PurchaseDate = DateTime.UtcNow,
                    CountrySource = "ES",
                    MarketplaceOrderId = "MKT123",
                    Owner = "owner",
                    CampaignId = "camp123",
                    Pricing = "standard",
                    CustomerInfo = new CustomerInfoModel
                    {
                        Email = "test@example.com",
                        Province = "Madrid",
                        StateOrRegion = "Madrid",
                        City = "Madrid",
                        PostalCode = "28001",
                        Nationality = "ES",
                        StreetType = "Calle",
                        StreetName = "Gran Via"
                    },
                    CustomAttributes = new List<CustomAttribute>
                    {
                        new CustomAttribute { Key = "CodCot", Value = "ABC" },
                        new CustomAttribute { Key = "VersionCot", Value = "1.0" }
                    }
                }
            };
        }

        [Fact]
        public void Validate_WithValidCommand_ShouldNotHaveErrors()
        {
            // Arrange
            var command = CreateValidCommand();

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldNotHaveAnyValidationErrors();
        }

        [Fact]
        public void Validate_WithNullPartnerOrder_ShouldHaveError()
        {
            // Arrange
            var command = new InsertPartnerOrderCommand { MarketplaceId = "some-id" };

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor(x => x.PartnerOrder);
        }

        [Fact]
        public void Validate_WithEmptyMarketplaceId_ShouldHaveError()
        {
            // Arrange
            var command = CreateValidCommand();
            command.MarketplaceId = string.Empty;

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor(x => x.MarketplaceId);
        }

        [Theory]
        [InlineData(null)]
        [InlineData("")]
        public void Validate_WithInvalidOrderStatus_ShouldHaveError(string status)
        {
            // Arrange
            var command = CreateValidCommand();
            command.PartnerOrder.OrderStatus = status;

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor(x => x.PartnerOrder.OrderStatus);
        }

        [Fact]
        public void Validate_WithMissingCustomerInfoFields_ForLDA_ShouldHaveErrors()
        {
            // Arrange
            var command = CreateValidCommand();
            command.PartnerOrder.CustomerInfo.City = "";

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor("PartnerOrder.CustomerInfo.City");
        }

        [Fact]
        public void Validate_WithMissingCustomAttributesCodCot_ShouldHaveError()
        {
            // Arrange
            var command = CreateValidCommand();
            command.PartnerOrder.CustomAttributes.RemoveAll(x => x.Key == "CodCot");

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor("PartnerOrder.CustomAttributes");
        }

        [Fact]
        public void Validate_WithMissingCustomAttributesVersionCot_ShouldHaveError()
        {
            // Arrange
            var command = CreateValidCommand();
            command.PartnerOrder.CustomAttributes.RemoveAll(x => x.Key == "VersionCot");

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor("PartnerOrder.CustomAttributes");
        }

        [Fact]
        public void Validate_WithPurchaseDateMinValue_ShouldHaveError()
        {
            // Arrange
            var command = CreateValidCommand();
            command.PartnerOrder.PurchaseDate = DateTime.MinValue;

            // Act
            var result = _validator.TestValidate(command);

            // Assert
            result.ShouldHaveValidationErrorFor(x => x.PartnerOrder.PurchaseDate);
        }
    }
}
