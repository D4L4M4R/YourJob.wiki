Ahora toca esta clase que necesito cubrir para SonarQube:

using Infrastructure;
using Omega.Business.Base.Enums;
using OmegaPartnerAPI.Application.Commands;
using OmegaPartnerAPI.Models;
using System;
using System.Collections.Generic;
using System.Runtime.CompilerServices;

[assembly: InternalsVisibleTo("OmegaPartnerAPI.IntegrationsTests")]
namespace OmegaPartnerAPI.Automapper
{
	internal class OrderMapper : IOrderMapper
	{
		/// <summary>
		/// Map order model to OrderCreateCommand
		/// </summary>
		/// <param name="orderModel"></param>
		/// <returns></returns>
		public OrderCreateCommand MapOrderModelToCommand(OrderModel orderModel)
		{
			if (orderModel == null)
			{
				return null;
			}


			PricingCommand pricingCommand = new PricingCommand(pricingId: orderModel?.Pricing?.PricingId,
															   yearKms: orderModel?.Pricing?.YearKms,
															   termInMonths: orderModel?.Pricing?.TermInMonths,
															   monthFee: orderModel?.Pricing?.MonthFee,
															   price: orderModel?.Pricing?.Price,
															   insuranceMonthFee: orderModel?.Pricing?.InsuranceMonthFee,
															   financeMode: FinanceModes.leasing,
															   annualMileageUnit: AnnualMileageUnit.Kms);

			CustomerInformationCommand customerInformationCommand = new CustomerInformationCommand(name: orderModel?.CustomerInfo?.Name,
																	surname1: orderModel?.CustomerInfo?.Surname1,
																	surname2: orderModel?.CustomerInfo?.Surname2,
																	idCard: orderModel?.CustomerInfo?.IdCard,
																	gender: orderModel?.CustomerInfo?.Gender,
																	occupation: orderModel?.CustomerInfo?.Occupation,
																	birthDate: orderModel?.CustomerInfo?.BirthDate,
																	email: orderModel?.CustomerInfo?.Email,
																	phone: orderModel?.CustomerInfo?.Phone,
																	province: orderModel?.CustomerInfo?.Province,
																	stateOrRegion: orderModel?.CustomerInfo?.StateOrRegion,
																	city: orderModel?.CustomerInfo?.City,
																	postalCode: orderModel?.CustomerInfo?.PostalCode,
																	nationality: orderModel?.CustomerInfo?.Nationality,
																	addressLine1: orderModel?.CustomerInfo?.AddressLine1,
																	addressLine2: orderModel?.CustomerInfo?.AddressLine2,
																	addressLine3: orderModel?.CustomerInfo?.AddressLine3,
																	addressLine4: null,
																	streetType: orderModel?.CustomerInfo?.StreetType,
																	streetName: orderModel?.CustomerInfo?.StreetName);

			List<CustomAttributeCommand> customAttributeCommands = MapCustomAttributesModelToCommand(orderModel);

			return new OrderCreateCommand(pricing: pricingCommand,
											customerInfo: customerInformationCommand,
											customAttributes: customAttributeCommands,
											reservationId: orderModel.ReservationId,
											orderModel.CampaignId,
											orderModel.CountrySource,
											orderModel.MarketplaceId,
											orderModel.MarketplaceOrderId);

		}

		/// <summary>
		/// Fill custom attributtes command
		/// </summary>
		/// <param name="orderModel"></param>
		/// <returns></returns>
		private List<CustomAttributeCommand> MapCustomAttributesModelToCommand(OrderModel orderModel)
		{
			ArgumentNullException.ThrowIfNull(orderModel);

			List<CustomAttributeCommand> result = new List<CustomAttributeCommand>();

			if (orderModel.CustomAttributes?.Count > 0)
			{
				foreach (var b in orderModel.CustomAttributes)
				{
					if (result.Find(p => p.Key == b.Key) == null)
					{
						result.Add(new CustomAttributeCommand(key: b.Key, value: b.Value));
					}
				}
			}
			return result;
		}

	}
}

Esta es la clase OrderModel:

	public class OrderModel : OrderBase
	{
		/// <summary>
		/// Pricing selected
		/// </summary>
		[JsonProperty("pricing")]
		public PricingModel Pricing { get; set; }
		/// <summary>
		/// Customer information
		/// </summary>
		[JsonProperty("customerInfo")]
		public CustomerInformationModel CustomerInfo { get; set; }
		/// <summary>
		/// List of custom attributes
		/// </summary>
		[JsonProperty("customAttributes")]
		public List<CustomAttributeModel> CustomAttributes { get; set; }
		/// <summary>
		/// Reservation internal Id of this order
		/// </summary>
		[JsonProperty("reservationId")]
		public int? ReservationId { get; set; }
	}

	public abstract class OrderBase
	{
		/// <summary>
		/// Internal GUID. Omega produced internal ID to identify the order
		/// </summary>
		public string Id { get; set; }

		/// <summary>
		/// Id of the campaign in the country
		/// </summary>
		[JsonProperty("campaignId")]
		public string CampaignId { get; set; }

		/// <summary>
		/// Country source / owner in CMS
		/// </summary>
		[JsonProperty("countrySource")]

		public string CountrySource { get; set; }
		/// <summary>
		/// PartnerId
		/// </summary>
		[JsonProperty("marketplaceId")]
		public string MarketplaceId { get; set; }

		/// <summary>
		/// Id of the order in the partner
		/// </summary>
		[JsonProperty("marketplaceOrderId")]
		public string MarketplaceOrderId { get; set; }
	}

Se puede usar Autofixture en los test para facilitar la creación de los objetos?