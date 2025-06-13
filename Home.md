Tengo que cubrir con tests L0 este fichero:

using Ald.Omega.Dispatcher.Domain.Enums;
using FluentValidation;
using Omega.Business.Enums;
using Omega.Business.Partner.Models.Order;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Ald.Omega.Dispatcher.Application.PartnerOrder
{
    public class OrderStatusValidator : AbstractValidator<InsertPartnerOrderCommand>
    {
        public OrderStatusValidator()
        {
            RuleFor(x => x.PartnerOrder.OrderStatus).Must(BeCorrectStatus)
                .WithErrorCode("OrderStatus")
                .WithMessage("Wrong Status");
        }

        protected bool BeCorrectStatus(string status)
        {
            try
            {
                OrderStatusEnum.New(status);
            }
            catch
            {
                return false;
            }
            return true;
        }
    }
    public class InsertPartnerOrderCommandValidator : AbstractValidator<InsertPartnerOrderCommand>
    {
        public InsertPartnerOrderCommandValidator()
        {
            RuleFor(p => p.PartnerOrder)
                .NotNull()
                .WithErrorCode("PartnerOrder")
                .WithMessage("Value can't be null");

            When(p => p.PartnerOrder != null, () =>
            {
                Include(new OrderStatusValidator());

                RuleFor(p => p.PartnerOrder.Id)
                    .NotNull()
                    .WithErrorCode("Id")
                    .WithMessage("Value can't be null");

                RuleFor(p => p.PartnerOrder.OrderStatus)
                    .NotNull()
                    .WithMessage("Value can't be null");


                RuleFor(p => p.PartnerOrder.PurchaseDate)
                   .GreaterThan(DateTime.MinValue)
                   .WithErrorCode("PurchaseDate")
                   .WithMessage("Wrong value");

                RuleFor(p => p.PartnerOrder.CountrySource)
                   .NotEmpty()
                   .WithMessage("Value can't be null or empty");

                RuleFor(p => p.PartnerOrder.MarketplaceOrderId)
                  .NotEmpty()
                  .WithMessage("Value can't be null or empty");

                RuleFor(p => p.PartnerOrder.Owner)
                   .NotEmpty()
                   .WithMessage("Value can't be null or empty");

                RuleFor(p => p.MarketplaceId)
                    .NotEmpty()
                    .WithErrorCode("MarketplaceId")
                    .WithMessage("Value can't be null or empty");

                RuleFor(p => p.PartnerOrder.CampaignId)
                   .NotEmpty()
                   .WithErrorCode("CampaignId")
                   .WithMessage("Value can't be null or empty");


                RuleFor(p => p.PartnerOrder.Pricing)
                   .NotEmpty()
                   .WithErrorCode("Pricing")
                   .WithMessage("Value can't be null or empty");

                When(p => p.PartnerOrder.CustomerInfo != null, () =>
                {
                    RuleFor(p => p.PartnerOrder.CustomerInfo.Email)
                        .NotEmpty()
                        .WithErrorCode("CustomerInfo.Email")
                        .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.Email)}': Value can't be null or empty");

                    When(p => p.MarketplaceId == MarketplaceEnum.LDA.MarketplaceId, () =>
                    {
                        RuleFor(p => p.PartnerOrder.CustomerInfo.Province)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.Province)}': Value can't be null or empty");

                        RuleFor(p => p.PartnerOrder.CustomerInfo.StateOrRegion)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.StateOrRegion)}': Value can't be null or empty");

                        RuleFor(p => p.PartnerOrder.CustomerInfo.City)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.City)}': Value can't be null or empty");

                        RuleFor(p => p.PartnerOrder.CustomerInfo.PostalCode)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.PostalCode)}': Value can't be null or empty");

                        RuleFor(p => p.PartnerOrder.CustomerInfo.Nationality)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.Nationality)}': Value can't be null or empty");

                        RuleFor(p => p.PartnerOrder.CustomerInfo.StreetType)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.StreetType)}': Value can't be null or empty");

                        RuleFor(p => p.PartnerOrder.CustomerInfo.StreetName)
                            .NotEmpty()
                            .WithErrorCode("customerInfo")
                            .WithMessage(p => $"'{nameof(p.PartnerOrder.CustomerInfo.StreetName)}': Value can't be null or empty");
                    });
                });

                When(p => p.PartnerOrder.CustomAttributes != null, () =>
                {
                    When(p => p.MarketplaceId == MarketplaceEnum.LDA.MarketplaceId, () =>
                    {
                        RuleFor(p => p.PartnerOrder.CustomAttributes.Any(p => p.Key == "CodCot"))
                            .Equal(true)
                            .WithErrorCode("CustomAttributes")
                            .WithMessage(p => "Custom attributes must contain 'CodCot' key with LDA");

                        RuleFor(p => p.PartnerOrder.CustomAttributes.Any(p => p.Key == "VersionCot"))
                            .Equal(true)
                            .WithErrorCode("CustomAttributes")
                            .WithMessage(p => "Custom attributes must contain 'VersionCot' key with LDA");

                    });
                });
            });
        }
    }
}



Lo que me extraña es que he visto que hay esta clase con estos tests pero aún así SonarQube dice que la clase está cubierta al 0%:

using Ald.Omega.Dispatcher.Application.PartnerOrder;
using AutoFixture;
using Omega.Business.Enums;
using Omega.Business.Partner.Models.Order;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests.Validators
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class InsertPartnerOrderCommandValidatorTest_L0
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
                    .With(x => x.OrderStatus, "accepted")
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
                    .With(x => x.OrderStatus, "accepted")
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
                    .With(x => x.OrderStatus, "accepted")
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
                    new() { Key = "CodCot", Value = "1" }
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
}
