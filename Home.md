He creado esta clase:

namespace OmegaPartnerAPI.Application.Test
{
    public class BookingServiceTest_L0
    {
        public BookingServiceTest_L0()
        {
            
        }
    }
}


Para hacer los tests L0 de esta clase:

using Ald.MasterDataServices;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDbRepository.Helpers;
using CosmosDbServices.Interfaces;
using Infrastructure;
using Microsoft.Extensions.Options;
using Omega.Business.Partner.Models.Order;
using OmegaCommunicator;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OrdersRepository;
using System;
using System.Text;
using System.Threading.Tasks;


namespace OmegaPartnerAPI.Application.Services
{
	/// <summary>
	/// Booking operations
	/// </summary>
	public class BookingService : OrderServiceBase, IBookingService
	{
		/// <summary>
		/// Constructor
		/// </summary>
		/// <param name="serviceSettings"></param>
		/// <param name="partnerSettings"></param>
		/// <param name="logService"></param>
		/// <param name="mapper"></param>
		/// <param name="ordersRepository"></param>
		/// <param name="campaignCosmosRepository"></param>
		/// <param name="omegaServiceCommunicator"></param>
		/// <param name="masterDataService"></param>
		/// <param name="partnerService"></param>        
		public BookingService(IOptions<ServiceSettings> serviceSettings, IOptions<PartnerSettings> partnerSettings, IPlasmaLogger logService, IMapper mapper, IOrdersCosmosRepository ordersRepository, ICampaignCosmosRepository campaignCosmosRepository, IOmegaServiceCommunicator omegaServiceCommunicator, IMasterDataService masterDataService, IPartnerService partnerService) : base(serviceSettings, partnerSettings, logService, mapper, ordersRepository, campaignCosmosRepository, omegaServiceCommunicator, partnerService, masterDataService)
		{
		}

		public async Task<bool> PatchBooking(OrderDocument bookingCosmos)
		{
			try
			{
				await UpdateBooking(bookingCosmos);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PatchBooking", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error updating order " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			return await ProcessPatch(bookingCosmos, changeMonthsPrice: true, changeStatus: false);

		}
		public async Task<bool> DeleteBooking(OrderDocument bookingCosmos)
		{
			bookingCosmos.OrderStatus = OrderStatus.RejectedbyCustomer.ToString();
			try
			{
				await UpdateBooking(bookingCosmos);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("DeleteBooking", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error deleting order " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			return await ProcessPatch(bookingCosmos, changeMonthsPrice: false, changeStatus: true);
		}

		private async Task<bool> ProcessPatch(OrderDocument bookingCosmos, bool changeMonthsPrice = false, bool changeStatus = false)
		{
			//Map order cosmos to order model
			var orderOmegaModel = _mapper.Map<PartnerOrderModel>(bookingCosmos);

			//Send order to OmegaAPI
			try
			{
				//Send request to Omega
				await _omegaServiceCommunicator.SendOrderPatchToOmegaAPI(orderOmegaModel, changeMonthsPrice: changeMonthsPrice, changeStatus: changeStatus);
				return true;
			}
			catch (TaskCanceledException ex)
			{
				_logService.WriteLog("SendOrderPatchToOmegaAPI", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Timeout waiting for an OmegaAPI response: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (ArgumentException ex)
			{
				_logService.WriteLog("SendOrderPatchToOmegaAPI", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Argument exception error: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			catch (Exception ex)
			{
				_logService.WriteLog("SendOrderPatchToOmegaAPI", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error sending order to OmegaAPI: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			return false;
		}
		/// <summary>
		/// Modify booking to include, remove return information
		/// </summary>
		/// <param name="bookingCosmos"></param>
		/// <returns></returns>
		public async Task<bool> ModifyBooking(OrderDocument bookingCosmos)
		{
			StringBuilder sb = new StringBuilder();
			try
			{
				//Encrypt before saving
				OrderEncrypter.EncryptOrder(bookingCosmos);
				await _ordersRepository.UpdateList(new System.Collections.Generic.List<OrderDocument>()
			{
				bookingCosmos
			}, sb);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("ModifyBooking", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error modifying order " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			//Encrypt before saving
			new OrderEncrypter().DecryptOrder(bookingCosmos);
			if (sb.Length > 0)
				return false;

			//Map order cosmos to order model
			var orderOmegaModel = _mapper.Map<PartnerOrderModel>(bookingCosmos);

			//Send order to OmegaAPI
			try
			{
				//Send request to Omega
				await _omegaServiceCommunicator.SendOrderPatchToOmegaAPI(orderOmegaModel, changeReturnInformation: true);
				return true;
			}
			catch (TaskCanceledException ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Timeout waiting for an OmegaAPI response: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (ArgumentException ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Argument exception error: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			catch (Exception ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error sending order to OmegaAPI: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			return false;
		}
		/// <summary>
		/// Complete booking -> set the new status to "delivery-date-confirmed"
		/// </summary>
		/// <param name="bookingCosmos"></param>
		/// <returns></returns>
		public async Task<bool> CompleteBooking(OrderDocument bookingCosmos)
		{
			ArgumentNullException.ThrowIfNull(bookingCosmos);
			//Take the original value
			bookingCosmos.OrderStatus = OrderStatus.DeliveryDateConfirmed.Code;
			await UpdateBooking(bookingCosmos);
			return await ProcessPatch(bookingCosmos, changeMonthsPrice: false, changeStatus: true);
		}

		private async Task UpdateBooking(OrderDocument bookingCosmos)
		{
			try
			{
				OrderEncrypter.EncryptOrder(bookingCosmos);
				await _ordersRepository.UpdateAsync(bookingCosmos);
				new OrderEncrypter().DecryptOrder(bookingCosmos);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("PatchBooking", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error updating order " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
	}
}

Me ayudas como antes a hacer los tests L0 para SonarQube?