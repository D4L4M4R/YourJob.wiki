Lo mismo con esta clase:

using Infrastructure;
using OmegaPartnerAPI.Application.Commands;
using OmegaPartnerAPI.Models;
using OmegaPartnerAPI.Models.Booking;
using PartnerCommunicator.Abstractions.Models;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Runtime.Serialization;

[assembly: InternalsVisibleTo("OmegaPartnerAPI.IntegrationsTests")]
namespace OmegaPartnerAPI.Automapper
{
	internal class BookingMapper : IBookingMapper
	{
		/// <summary>
		/// Map OrderDocument to BookingModel
		/// </summary>
		/// <param name="order"></param>
		/// <returns></returns>
		public BookingModel ToBooking(OrderDocument order)
		{
			if (order == null)
			{
				return null;
			}

			return new BookingModel
			{
				Id = order.Id,
				AccountName = FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.AccountName)),
				Currency = FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.Currency)),
				StartDate = DateTimeOffset.TryParse(FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.StartDate)), out var aux) ? aux : DateTimeOffset.Now.Date,
				CustomAttributes = FillCustomAttributes(order.CustomAttributes),
				CampaignId = order.CampaignId,
				CountrySource = order.CountrySource,
				FulfilmentAddress = new FulfilmentAddressModel()
				{
					Address1 = order.CustomerInfo?.AddressLine1,
					Address2 = order.CustomerInfo?.AddressLine2,
					Address3 = order.CustomerInfo?.AddressLine3,
					Address4 = order.CustomerInfo?.AddressLine4,
					Phone = order.CustomerInfo?.Phone,
					StateOrRegion = order.CustomerInfo?.StateOrRegion,
					City = order.CustomerInfo?.City,
					PostCode = order.CustomerInfo?.PostalCode,
					BusinessName = order.CustomerInfo?.BusinessName,
					LocationCode = FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.FulfilmentAddress.LocationCode)),
					FulfilmentType = Enum.TryParse<FulfilmentType>(FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.FulfilmentAddress.FulfilmentType)), out var result) ? result : FulfilmentType.Delivery
				},
				Driver = order.CustomerInfo?.Name,
				DurationMonths = order.Pricing?.TermInMonths ?? 0,
				AnnualMileage = order.Pricing?.YearKms ?? 0,
				AnnualMileageUnit = !string.IsNullOrWhiteSpace(order.Pricing?.AnnualMileageUnit) && order.Pricing.AnnualMileageUnit.Equals(AnnualMileageUnit.Kms.ToString(), StringComparison.CurrentCultureIgnoreCase) ? AnnualMileageUnit.Kms : AnnualMileageUnit.Miles,
				MarketplaceId = order.MarketplaceId,
				FleetManager = order.CustomerInfo?.Email,
				MarketplaceOrderId = order.MarketplaceOrderId,
				Price = (order.Pricing.Price ?? order.Pricing.MonthFee) ?? 0,
				DeliveryFee = double.TryParse(FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.DeliveryFee)), out var df) ? df : (double?)null,
				RelocationFee = double.TryParse(FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.RelocationFee)), out var rf) ? rf : (double?)null,
				PreviousBookingId = FindCustomAttribute(order.CustomAttributes, nameof(BookingModel.PreviousBookingId))
			};
		}

		/// <summary>
		/// Fill custom attributtes removing the typified
		/// </summary>
		/// <param name="customAttributes"></param>
		/// <returns></returns>
		private static List<CustomAttributeModel> FillCustomAttributes(List<CustomAttribute> customAttributes)
		{
			List<CustomAttributeModel> result = null;
			if (customAttributes?.Count > 0)
			{
				result = customAttributes.Where(p => p.Key != nameof(BookingModel.DeliveryFee) &&
				p.Key != nameof(BookingModel.RelocationFee) &&
				p.Key != nameof(BookingModel.FulfilmentAddress.LocationCode) &&
				p.Key != nameof(BookingModel.FulfilmentAddress.FulfilmentType) &&
				p.Key != nameof(BookingModel.StartDate) &&
				p.Key != nameof(BookingModel.Currency) &&
				p.Key != nameof(BookingModel.PreviousBookingId) &&
				p.Key != nameof(BookingModel.AccountName))
					.Select(p => new CustomAttributeModel()
					{
						Key = p.Key,
						Value = p.Value
					}).ToList();

			}
			return result;
		}

		/// <summary>
		/// To return info from Order
		/// </summary>
		/// <param name="order"></param>
		/// <returns></returns>
		public ReturnInfoModel ToReturnInfo(RepositoryCosmosDB.Models.OrderDocument order)
		{
			if (order?.ReturnInformation == null)
			{
				return null;
			}
			return new ReturnInfoModel
			{
				ReturnDate = order.ReturnInformation?.ReturnDate ?? DateTime.Now,
				ReturnAddress = new FulfilmentAddressModel()
				{
					Address1 = order.ReturnInformation?.ReturnAddress?.Address1,
					Address2 = order.ReturnInformation?.ReturnAddress?.Address2,
					Address3 = order.ReturnInformation?.ReturnAddress?.Address3,
					Address4 = order.ReturnInformation?.ReturnAddress?.Address4,
					Phone = order.ReturnInformation?.ReturnAddress?.Phone,
					StateOrRegion = order.ReturnInformation?.ReturnAddress?.StateOrRegion,
					BusinessName = order.ReturnInformation?.ReturnAddress?.BusinessName,
					City = order.ReturnInformation?.ReturnAddress?.City,
					FulfilmentType = order.ReturnInformation?.ReturnAddress?.FulfilmentType ?? FulfilmentType.Collection,
					LocationCode = order.ReturnInformation?.ReturnAddress?.LocationCode,
					PostCode = order.ReturnInformation?.ReturnAddress?.PostCode
				}
			};
		}

		/// <summary>
		/// Find CustomAttribute key
		/// </summary>
		/// <param name="customAttributes"></param>
		/// <param name="key"></param>
		/// <returns></returns>
		private static string FindCustomAttribute(List<CustomAttribute> customAttributes, string key)
		{
			return customAttributes?.Find(p => p.Key == key)?.Value;
		}

		/// <summary>
		/// With return info model, fill the cosmos order
		/// </summary>
		/// <param name="order"></param>
		/// <param name="returnInfoModel"></param>
		/// <returns></returns>
		public OrderDocument ToOrderFromReturnInfo(OrderDocument order, ReturnInfoModel returnInfoModel)
		{
			if (order == null)
			{
				return order;
			}
			if (returnInfoModel == null)
			{
				order.ReturnInformation = null;
			}
			else
			{
				order.ReturnInformation = new ReturnInfo()
				{
					ReturnDate = returnInfoModel.ReturnDate,
					ReturnAddress = new ReturnAddress()
					{
						Address1 = returnInfoModel.ReturnAddress?.Address1,
						Address2 = returnInfoModel.ReturnAddress?.Address2,
						Address3 = returnInfoModel.ReturnAddress?.Address3,
						Address4 = returnInfoModel.ReturnAddress?.Address4,
						Phone = returnInfoModel.ReturnAddress?.Phone,
						StateOrRegion = returnInfoModel.ReturnAddress?.StateOrRegion,
						BusinessName = returnInfoModel.ReturnAddress?.BusinessName,
						City = returnInfoModel.ReturnAddress?.City,
						FulfilmentType = returnInfoModel.ReturnAddress?.FulfilmentType,
						LocationCode = returnInfoModel.ReturnAddress?.LocationCode,
						PostCode = returnInfoModel.ReturnAddress?.PostCode
					}
				};
			}
			return order;
		}

		private string GetEnumMemberAttrValue(Type enumType, object enumVal)
		{
			var memInfo = enumType.GetMember(enumVal.ToString());
			var attr = memInfo[0].GetCustomAttributes(false).OfType<EnumMemberAttribute>().FirstOrDefault();
			if (attr != null)
			{
				return attr.Value;
			}

			return null;
		}

		/// <summary>
		/// Map booking model to BookingCreateCommand
		/// </summary>
		/// <param name="bookingModel"></param>
		/// <returns></returns>
		public BookingCreateCommand MapBookingModelToCommand(BookingModel bookingModel)
		{
			if (bookingModel == null)
			{
				return null;
			}

			var fulfilmentTypeKey = bookingModel.CustomAttributes?.Find(p => p.Key == nameof(BookingCreateCommand.FulfilmentAddress.FulfilmentType))?.Value;
			var fulfilmentType = Enum.TryParse<FulfilmentType>(fulfilmentTypeKey, out var result) ? result : FulfilmentType.Delivery;

			FulfilmentAddressCommand fulfilmentAddress = null;

			if (bookingModel?.FulfilmentAddress != null)
			{
				fulfilmentAddress = new FulfilmentAddressCommand(address1: bookingModel.FulfilmentAddress?.Address1,
																	address2: bookingModel.FulfilmentAddress?.Address2,
																	address3: bookingModel.FulfilmentAddress?.Address3,
																	address4: bookingModel.FulfilmentAddress?.Address4,
																	businessName: bookingModel.FulfilmentAddress?.BusinessName,
																	city: bookingModel.FulfilmentAddress?.City,
																	postCode: bookingModel.FulfilmentAddress?.PostCode,
																	stateOrRegion: bookingModel.FulfilmentAddress?.StateOrRegion,
																	phone: bookingModel.FulfilmentAddress?.Phone,
																	fulfilmentType: fulfilmentType,
																	locationCode: bookingModel.FulfilmentAddress?.LocationCode);
			}

			BookingCreateCommand bookingCreateCommand = new BookingCreateCommand(accountName: bookingModel.AccountName,
											price: bookingModel.Price,
											currency: bookingModel.Currency,
											durationMonths: bookingModel.DurationMonths,
											startDate: bookingModel.StartDate,
											fulfilmentAddress: fulfilmentAddress,
											deliveryFee: bookingModel.DeliveryFee,
											relocationFee: bookingModel.RelocationFee,
											driver: bookingModel.Driver,
											annualMileage: bookingModel.AnnualMileage,
											annualMileageUnit: bookingModel.AnnualMileageUnit,
											fleetManager: bookingModel.FleetManager,
											previousBookingId: bookingModel.PreviousBookingId,
											bookingInfo: new BookingInfoCommand(bookingModel.AccountName, bookingModel.Currency, bookingModel.StartDate, bookingModel.RelocationFee, bookingModel.DeliveryFee, bookingModel.PreviousBookingId, bookingModel.FulfilmentAddress?.LocationCode, bookingModel.FulfilmentAddress?.FulfilmentType, bookingModel.CustomAttributes?.Select(p => new CustomAttributeCommand(key: p.Key, value: p.Value))?.ToList()),
											bookingModel.CampaignId,
											bookingModel.CountrySource,
											bookingModel.MarketplaceId,
											bookingModel.MarketplaceOrderId
											);


			return bookingCreateCommand;

		}



	}
}

He creado esta:

using AutoFixture;
using OmegaPartnerAPI.Automapper;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace OmegaPartnerAPI.IntegrationsTests.Automapper
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class BookingMapperTest_L0
    {
        private readonly Fixture _fixture;
        private readonly BookingMapper _mapper;

        public BookingMapperTest_L0()
        {
            _fixture = new Fixture();
            _mapper = new BookingMapper();
        }


    }
}
