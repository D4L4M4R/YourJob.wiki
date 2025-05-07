Ahora vamos con esta clase:

using Ald.MasterDataServices;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDbRepository.Helpers;
using CosmosDbServices.Interfaces;
using Infrastructure;
using Infrastructure.Extensions;
using Microsoft.Azure.Cosmos;
using Microsoft.Extensions.Options;
using Omega.Business.Base.Enums;
using Omega.Business.Partner.Models.Order;
using Omega.Business.Validation;
using OmegaCommunicator;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OrdersRepository;
using System;
using System.Collections.Generic;
using System.Net;
using System.Threading;
using System.Threading.Tasks;

namespace OmegaPartnerAPI.Application.Services
{
	public abstract class OrderServiceBase
	{
		/// <summary>
		/// To write in cosmos
		/// </summary>
		protected readonly ServiceSettings _serviceSettings;
		/// <summary>
		/// log errors
		/// </summary>
		protected readonly IPlasmaLogger _logService;
		/// <summary>
		/// Delete and create orders in cosmos
		/// </summary>
		protected readonly IOrdersCosmosRepository _ordersRepository;
		/// <summary>
		/// Get related campaign and update stock
		/// </summary>
		protected readonly ICampaignCosmosRepository _campaignCosmosRepository;
		/// <summary>
		/// To connect with Omega
		/// </summary>
		protected readonly IOmegaServiceCommunicator _omegaServiceCommunicator;
		/// <summary>
		/// To get the partner 
		/// </summary>
		protected readonly IPartnerService _partnerService;
		/// <summary>
		/// Partner settings
		/// </summary>
		protected readonly PartnerSettings _partnerSettings;

		//Mutex
		protected static Mutex mut = new Mutex();
		/// <summary>
		/// Mapper from order to order cosmos
		/// </summary>
		protected readonly IMapper _mapper;
		/// <summary>
		/// master data service to use the dictionary
		/// </summary>
		protected readonly IMasterDataService _masterDataService;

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
		/// <param name="partnerService"></param>
		/// <param name="masterDataService"></param>
		public OrderServiceBase(IOptions<ServiceSettings> serviceSettings,
							IOptions<PartnerSettings> partnerSettings,
							IPlasmaLogger logService,
							IMapper mapper,
							IOrdersCosmosRepository ordersRepository,
							ICampaignCosmosRepository campaignCosmosRepository,
							IOmegaServiceCommunicator omegaServiceCommunicator,
							IPartnerService partnerService,
							IMasterDataService masterDataService)
		{
			_serviceSettings = serviceSettings.Value;
			_logService = logService;
			_ordersRepository = ordersRepository;
			_campaignCosmosRepository = campaignCosmosRepository;
			_omegaServiceCommunicator = omegaServiceCommunicator;
			_masterDataService = masterDataService;
			_partnerService = partnerService;
			_partnerSettings = partnerSettings.Value;
			_mapper = mapper;

		}
		/// <summary>
		/// Capitalize occupation and change street type
		/// </summary>
		/// <param name="orderOmegaModel"></param>
		/// <param name="campaign"></param>
		/// <param name="partnerDictionaryTenant"></param>
		/// <param name="useMapping"></param>
		/// <returns></returns>
		private PartnerOrderModel ParseOrder(PartnerOrderModel orderOmegaModel, CampaignDocument campaign, string partnerDictionaryTenant, bool useMapping = true)
		{
			if (useMapping)
			{
				Omega.Business.Validation.MappingDictionary data = null;
				string streetTypeDefaultValueES = "CL";
				string occupationDefaultValueES = orderOmegaModel.CustomerInfo?.Occupation?.Capitalize();
				string traslatedStreetType = string.Empty;
				string traslatedOcupation = string.Empty;
				string traslatedGender = string.Empty;
				string traslatedNationality = string.Empty;
				try
				{
					data = _masterDataService.MapDataBetweenTenants(partnerDictionaryTenant, campaign.CountrySourceParsed);
				}
				catch (Exception ex)
				{
					_logService.WriteLog("MapDataBetweenTenants", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting dictionary  FROM {campaign.MarketplaceId} TO {campaign.CountrySource}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				}
				if (orderOmegaModel.CustomerInfo != null)
				{
					if (data != null)
					{
						traslatedStreetType = data.GimeTheValue(FieldType.o_streetType, orderOmegaModel?.CustomerInfo?.StreetType);
						traslatedOcupation = data.GimeTheValue(FieldType.o_occupation, orderOmegaModel?.CustomerInfo?.Occupation);
						traslatedGender = data.GimeTheValue(FieldType.o_gender, orderOmegaModel?.CustomerInfo?.Gender);
						traslatedNationality = data.GimeTheValue(FieldType.o_nationality, orderOmegaModel?.CustomerInfo?.Nationality);
					}
					if (orderOmegaModel?.CustomerInfo?.StreetType != null)
					{
						orderOmegaModel.CustomerInfo.StreetType = string.IsNullOrWhiteSpace(traslatedStreetType) ? (campaign.CountrySourceParsed == "ES" ? streetTypeDefaultValueES : orderOmegaModel.CustomerInfo.StreetType) : traslatedStreetType;
					}
					if (orderOmegaModel?.CustomerInfo?.Occupation != null)
					{
						orderOmegaModel.CustomerInfo.Occupation = string.IsNullOrWhiteSpace(traslatedOcupation) ? (campaign.CountrySourceParsed == "ES" ? occupationDefaultValueES : orderOmegaModel.CustomerInfo.Occupation) : traslatedOcupation;
					}
					if (orderOmegaModel?.CustomerInfo?.Gender != null)
					{
						orderOmegaModel.CustomerInfo.Gender = string.IsNullOrWhiteSpace(traslatedGender) ? orderOmegaModel.CustomerInfo.Gender : traslatedGender;
					}
					if (orderOmegaModel?.CustomerInfo?.Nationality != null)
					{
						orderOmegaModel.CustomerInfo.Nationality = string.IsNullOrWhiteSpace(traslatedNationality) ? orderOmegaModel.CustomerInfo.Nationality : traslatedNationality;
					}
				}

			}
			//We have to use the owner
			orderOmegaModel.CountrySource = campaign.CountrySource;
			orderOmegaModel.Owner = campaign.CountrySourceParsed;

			return orderOmegaModel;

		}
		/// <summary>
		/// Send to omega the order
		/// </summary>
		/// <param name="orderCosmos"></param>
		/// <param name="campaign"></param>
		/// <param name="partnerDictionaryTenant"></param>
		/// <param name="useMapping">Map the order fields to traslate them to Omega expects</param>
		/// <returns></returns>
		protected virtual internal async Task<PartnerOrderResponseModel> ProcessOrderPartnerAsync(OrderDocument orderCosmos, CampaignDocument campaign, string partnerDictionaryTenant, bool useMapping = true)
		{
			PartnerOrderModel orderOmegaModel = null;
			PartnerOrderResponseModel orderResponse = null;

			//If fails, stop the process
			orderCosmos = CreateOrderInternally(orderCosmos);

			//Map order cosmos to order model
			orderOmegaModel = _mapper.Map<PartnerOrderModel>(orderCosmos);


			//Parse order to leave as Omega is expecting
			//Include in the orderOmegaModel the correct owner and countrySource
			ParseOrder(orderOmegaModel, campaign, partnerDictionaryTenant, useMapping: useMapping);

			//Send order to OmegaAPI
			try
			{
				//Send request to Omega
				orderResponse = await _omegaServiceCommunicator.SendOrderToOmegaAPI(orderOmegaModel);
			}
			catch (TaskCanceledException ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Timeout waiting for an OmegaAPI response: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				await DeleteOrder(orderCosmos);
				throw;
			}
			catch (ArgumentException ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Argument exception error: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				await DeleteOrder(orderCosmos);
				throw;
			}
			catch (Infrastructure.Exceptions.OmegaAPICommunicationException ex)
			{
				//With a conflict is because the country couldn't validate the order
				//Only delete the order if it's not a conflict
				if (ex.StatusCode != (int)HttpStatusCode.Conflict)
				{
					_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error sending order to OmegaAPI: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					await DeleteOrder(orderCosmos);
				}
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error sending order to OmegaAPI: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				await DeleteOrder(orderCosmos);
				throw;
			}
			if (orderResponse == null)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error sending order to OmegaAPI: No response from OmegaAPI");
				throw new Exception("Error sending order to OmegaAPI: No response from OmegaAPI");
			}

			//It doesn't break the flow
			await UpdateCampaignStock(orderCosmos, orderResponse, campaign);
			return orderResponse;
		}
		/// <summary>
		/// Delete order if error when it is sent to Omega
		/// </summary>
		/// <param name="orderCosmos"></param>
		protected async Task DeleteOrder(OrderDocument orderCosmos)
		{
			try
			{
				await _ordersRepository.DeleteAsync(orderCosmos.Id, orderCosmos.CountrySource);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Order Id '{orderCosmos.MarketplaceOrderId}' already exists: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
		}

		/// <summary>
		/// Create order internally - store in cosmos
		/// NOT CAN BE ASYNC due to the mutex
		/// </summary>
		/// <param name="orderCosmos"></param>
		protected virtual internal OrderDocument CreateOrderInternally(OrderDocument orderCosmos)
		{
			mut.WaitOne();
			try
			{
				if (CheckIfOrderExists(orderCosmos))
				{
					_logService.WriteLog("CreateOrder", LogCodes.OrdersReceived, errorDescription: $"MarketplaceOrderId ({orderCosmos.MarketplaceOrderId}) already exists");
					throw new InvalidOperationException($"MarketplaceOrderId ({orderCosmos.MarketplaceOrderId}) already exists");
				}
			}
			catch (ArgumentException)
			{
				mut.ReleaseMutex();
				throw;
			}
			catch (InvalidOperationException)
			{
				mut.ReleaseMutex();
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error validating if the order Id already exists in Cosmos: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				mut.ReleaseMutex();
				throw;
			}

			try
			{
				//Encrypt data before store it
				OrderEncrypter.EncryptOrder(orderCosmos);
				_ordersRepository.AddAsync(orderCosmos).GetAwaiter().GetResult();
				new OrderEncrypter().DecryptOrder(orderCosmos);
			}
			catch (CosmosException ex)
			{
				if (ex.StatusCode == HttpStatusCode.Conflict)
				{
					_logService.WriteLog("CreateOrder", LogCodes.OrdersReceived, errorDescription: $"Order Id '{orderCosmos.MarketplaceOrderId}' already exists: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				}
				else
				{
					_logService.WriteLog("CreateOrder", LogCodes.OrdersReceived, errorDescription: "Error storing the order in Cosmos: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				}
				mut.ReleaseMutex();
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error storing the order in Cosmos: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				mut.ReleaseMutex();
				throw;
			}

			mut.ReleaseMutex();
			return orderCosmos;
		}

		/// <summary>
		/// Update the stock of the related campaign
		/// </summary>
		/// <param name="orderCosmos"></param>
		/// <param name="orderResponse"></param>
		/// <param name="campaign"></param>
		/// <returns></returns>
		protected async Task UpdateCampaignStock(OrderDocument orderCosmos, PartnerOrderResponseModel orderResponse, CampaignDocument campaign)
		{
			if (campaign == null)
			{
				_logService.WriteLog("CreateOrder", LogCodes.OrdersReceived, errorDescription: $"Error updating stock in campaign {orderCosmos.CampaignId}", exceptionMessage: "No campaign to update stock");
				return;
			}
			try
			{
				await _campaignCosmosRepository.UpdateCampaignStock(campaign, orderResponse.FinalStock);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("CreateOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error updating stock in campaign {orderCosmos.CampaignId} : " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
		}

		protected internal virtual bool CheckIfOrderExists(OrderDocument orderModel)
		{
			//Check if marketplaceOrderId already exists
			try
			{
				var ordersId = new List<string>
				{
					orderModel.MarketplaceOrderId
				};
				var order = _ordersRepository.GetOrdersByMarketplaceId(ordersId, orderModel.MarketplaceId);
				if (order?.Count > 0)
				{
					return true;
				}
			}
			catch (Exception ex)
			{
				_logService.WriteLog(nameof(orderModel.MarketplaceOrderId), Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting order by Id: '{orderModel.MarketplaceOrderId}'.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			return false;
		}
	}
}


La clase de test será la misma en la que estaba antes. Necesitas que te diga lo que no está cubierto, o lo puedes saber tú?