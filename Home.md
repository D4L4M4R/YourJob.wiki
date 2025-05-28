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
            Include(new OrderStatusValidator());

            RuleFor(p => p.PartnerOrder)
                .NotNull()
                .WithErrorCode("PartnerOrder")                
                .WithMessage("Value can't be null");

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
                    RuleFor(p => p.PartnerOrder.CustomAttributes.Any(p=>p.Key== "CodCot"))
                        .Equal(true)
                        .WithErrorCode("CustomAttributes")
                        .WithMessage(p => "Custom attributes must contain 'CodCot' key with LDA");

                    RuleFor(p => p.PartnerOrder.CustomAttributes.Any(p => p.Key == "VersionCot"))
                        .Equal(true)
                        .WithErrorCode("CustomAttributes")
                        .WithMessage(p => "Custom attributes must contain 'VersionCot' key with LDA");

                });
            });
        }        
    }
}
