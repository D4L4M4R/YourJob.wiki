Ahora tengo esta clase:

using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDbRepository.Helpers;
using CosmosDbServices.Interfaces;
using Infrastructure;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Omega.Business.Base.Enums;
using Omega.Business.Partner.Models.Order;
using OmegaCommunicator;
using OmegaPartnerAPI.Models;
using PartnerCommunicator.Abstractions.Exceptions;
using PartnerCommunicator.Abstractions.Handlers;
using PartnerCommunicator.Abstractions.InfoModels;
using PartnerCommunicator.Abstractions.Operations;
using PartnerCommunicator.LDA;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OperationErrorRepository;
using RepositoryCosmosDB.OrdersRepository;
using RepositoryCosmosDB.SubmissionRepository;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;

namespace OmegaPartnerAPI.Services
{
	/// <summary>
	/// Submit feeds service for order operations
	/// </summary>
	public class SubmitFeedsOrderService : SubmitFeedBase, ISubmitFeedsOrderService
	{
		private readonly IOrdersCosmosRepository _ordersCosmosRepository;
		private readonly ICampaignCosmosRepository _campaignCosmosRepository;
		private readonly IPlasmaLogger _logService;

		private readonly PartnerGlobalSettings _partnerGlobalSettings;
		protected readonly IOperationErrorRepository _closeOperationInfoRepository;
		private readonly IHttpClientFactory _httpClientFactory;
		private readonly IPartnerService _partnerService;
		private readonly IOmegaServiceCommunicator _omegaServiceCommunicator;

		/// <summary>
		/// Default constructor
		/// </summary>
		/// <param name="ordersCosmosRepository"></param>
		/// <param name="campaignCosmosRepository"></param>
		/// <param name="serviceSettings"></param>
		/// <param name="submissionCosmosRepository"></param>
		/// <param name="logService"></param>
		/// <param name="partnerGlobalSettings"></param>
		/// <param name="closeOperationInfoRepository"></param>
		/// <param name="httpClientFactory"></param>        
		/// <param name="partnerService"></param>
		/// <param name="omegaServiceCommunicator"></param>
		public SubmitFeedsOrderService(
		   IOrdersCosmosRepository ordersCosmosRepository,
		   ICampaignCosmosRepository campaignCosmosRepository,
		   IOptions<ServiceSettings> serviceSettings,
		   ISubmissionCosmosRepository submissionCosmosRepository,
		   IPlasmaLogger logService,
		   IOptions<PartnerGlobalSettings> partnerGlobalSettings,
		   IOperationErrorRepository closeOperationInfoRepository,
		   IHttpClientFactory httpClientFactory,
		   IPartnerService partnerService,
		   IOmegaServiceCommunicator omegaServiceCommunicator) : base(submissionCosmosRepository, serviceSettings)
		{
			_ordersCosmosRepository = ordersCosmosRepository;
			_campaignCosmosRepository = campaignCosmosRepository;
			_logService = logService;
			_partnerGlobalSettings = partnerGlobalSettings.Value;
			_closeOperationInfoRepository = closeOperationInfoRepository;
			_httpClientFactory = httpClientFactory;
			_partnerService = partnerService;
			_omegaServiceCommunicator = omegaServiceCommunicator;
		}


		/// <summary>
		/// Process the content of an order feed object
		/// Get the orders information
		/// Process each order
		/// Save the result in submission table
		/// </summary>
		/// <param name="jsonOrders"></param>
		/// <param name="owner"></param>
		/// <param name="marketplaceId">Marketplace Id related with the operation</param>
		/// <returns></returns>
		public async Task<string> SubmitOrderFeed(string jsonOrders, string owner, string marketplaceId)
		{
			List<OrderModificationPartner> orderModificationList = null;
			StringBuilder errors = new StringBuilder();
			bool submissionResultOk = true;
			var submissionId = Guid.NewGuid().ToString();
			SubmissionDocument submission = new SubmissionDocument()
			{
				Id = submissionId,
				EntityType = "order",
				DateAdd = DateTime.Now,
				ErrorEntities = new List<EntityResult>()
			};

			try
			{
				orderModificationList = JsonConvert.DeserializeObject<List<OrderModificationPartner>>(jsonOrders);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("SubmitOrderFeed", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"JsonOrders: {jsonOrders} - Error deserializing json: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				await SaveSubmissionError(submission, "Error deserializing json");
				return null;
			}

			if (orderModificationList == null || orderModificationList.Count == 0)
			{
				return null;
			}
			foreach (var order in orderModificationList)
			{
				if (string.IsNullOrWhiteSpace(order?.InternalOmegaId))
				{
					_logService.WriteLog("SubmitOrderFeed", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Order without internal order id. Order {order.MarketplaceOrderId}", receivedjson: jsonOrders);
					return null;
				}
				try
				{
					var errorList = await ProcessSubmissionOrder(order, submission, owner, marketplaceId);
					if (errorList?.Count > 0)
					{
						submissionResultOk &= !(errorList.Any(p => p.ErrorType == PartnerCommunicator.Abstractions.Models.Error.Type.Error));
						var entityResult = new EntityResult()
						{
							EntityId = order.MarketplaceOrderId,
							Errors = new List<string>()
						};
						//Print errors
						foreach (var e in errorList)
						{
							entityResult.Errors.Add($"{e.ErrorType} - {e.Description}");
							errors.AppendLine($"{e.ErrorType}-{e.Description}");
						}
						submission.ErrorEntities.Add(entityResult);
					}
				}
				catch (Exception ex)
				{
					_logService.WriteLog("ProcessSubmissionOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error processing order {order.InternalOmegaId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					errors.AppendLine($"Error sending order {order.InternalOmegaId} to {order.MarketplaceId}");
				}
			}

			//Save the submission
			submission.ErrorMessage = errors.ToString();
			submission.EntityIds = orderModificationList.Select(s => s.MarketplaceOrderId).ToList();
			submission.Correct = submissionResultOk;
			await SaveSubmission(submission);

			return submissionId;
		}

		/// <summary>
		/// Patch InsuranceReference to Omega order 
		/// </summary>
		/// <returns></returns>
		public async Task<bool> PatchOrderToOmegaApi(OrderModificationPartner order, string poliza)
		{

			try
			{
				await _omegaServiceCommunicator.SendOrderPatchToOmegaAPI(new PartnerOrderModel()
				{
					Id = order.InternalOmegaId
				}, changeInsuranceRef: true, poliza: poliza);
				return true;
			}
			catch (Exception ex)
			{
				_logService.WriteLog(order?.InternalOmegaId, Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error sending patch order {order?.InternalOmegaId} poliza: {poliza}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				return false;
			}
		}


		/// <summary>
		/// For each order, we process it
		/// </summary>
		/// <param name="orderModificationModel"></param>
		/// <param name="submission"></param>
		/// <param name="owner"></param>
		/// <param name="marketplaceId">Marketplace Id related with the operation</param>
		/// <returns></returns>
		internal protected virtual async Task<List<PartnerCommunicator.Abstractions.Models.Error>> ProcessSubmissionOrder(OrderModificationPartner orderModificationModel, SubmissionDocument submission, string owner, string marketplaceId)
		{
			List<PartnerCommunicator.Abstractions.Models.Error> result = new List<PartnerCommunicator.Abstractions.Models.Error>();
			OrderDocument currentOrder = null;
			CampaignDocument currentCampaign = null;
			PartnerDocument partner = null;
			OrderStatus orderStatus = null;
			try
			{
				orderStatus = OrderStatus.New(orderModificationModel.OrderStatus);
			}
			catch (Exception ex)
			{
				_logService.WriteLog(orderModificationModel.InternalOmegaId, Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting order status", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Generic error - processing order {orderModificationModel.MarketplaceOrderId} to {marketplaceId} Status {orderModificationModel.OrderStatus} can't be proccesed",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
			}
			partner = _partnerService.GetPartnerByCode(marketplaceId);
			var _operationClient = new OperationsClientOrders(partner, _serviceSettings, _partnerGlobalSettings, _httpClientFactory, orderModificationModel.UseIDFDigitalFunnel ?? false);


			try
			{
				currentOrder = _ordersCosmosRepository.GetOrderByOrderMarketplaceId(orderModificationModel.MarketplaceOrderId, marketplaceId);
				if (currentOrder != null)
				{
					currentCampaign = _campaignCosmosRepository.GetCampaignById(currentOrder.CampaignId, currentOrder.MarketplaceId, owner: owner, countrySource: currentOrder.CountrySource);
					//IMPORTANT:: We need to know the new order status
					currentOrder.OrderStatus = orderStatus.Code;
				}
			}
			catch (Exception ex)
			{
				_logService.WriteLog("ProcessSubmissionOrder", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting the order {orderModificationModel.MarketplaceOrderId} {owner}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Internal Server Error - Processing Order {orderModificationModel.InternalOmegaId} and countrySource {owner} - {ex.Message}",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
			}
			if (currentOrder == null)
			{
				_logService.WriteLog("ProcessSubmissionOrder", Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Error getting the campaign for the order CId:{currentOrder.CampaignId} MKID:{currentOrder.MarketplaceId} CS:{currentOrder.CountrySource}");
				return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Internal Server Error - Processing Order {orderModificationModel.MarketplaceOrderId} and marketplaceId {marketplaceId} - the order can't be found",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
			}
			if (currentCampaign == null)
			{
				_logService.WriteLog("ProcessSubmissionOrder", Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Error getting the campaign for the order CId:{currentOrder.CampaignId} MKID:{currentOrder.MarketplaceId} CS:{currentOrder.CountrySource}");
				return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Internal Server Error - Processing Order {orderModificationModel.InternalOmegaId} and countrySource {owner} - the campaign can't be found",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
			}
			switch (orderStatus)
			{
				case OrderStatus o when o == OrderStatus.DeliveryDateConfirmed:
					var submitCloseOperationObject = _operationClient?.GetFactory()?.GetCloseOperationOperation();
					try
					{
						result = await DeliveryOrder(currentOrder, currentCampaign, submitCloseOperationObject, orderModificationModel, submission, partner.Code);
					}
					catch
					{
						throw;
					}
					finally
					{
						if (submitCloseOperationObject is IDisposable disposable)
						{
							disposable.Dispose();
						}
					}
					break;
				default:
					var submitOrderChangeObject = _operationClient?.GetFactory()?.GetSubmitChangeOrderStatusOperation();
					try
					{
						result = await ChangeOrderStatus(currentOrder, currentCampaign, submitOrderChangeObject, orderModificationModel, partner.Code);
					}
					catch
					{

						throw;
					}
					finally
					{
						if (submitOrderChangeObject is IDisposable disposable)
						{
							disposable.Dispose();
						}
					}
					break;

			}
			return result;
		}
		/// <summary>
		/// Call to the marketplace if everything is ok, change the status locally
		/// </summary>
		/// <param name="currentOrder"></param>
		/// <param name="currentCampaign"></param>
		/// <param name="submitChangeOrderStatusBase"></param>
		/// <param name="orderModificationModel"></param>
		/// <param name="partnerCode"></param>
		/// <returns></returns>
		internal protected virtual async Task<List<PartnerCommunicator.Abstractions.Models.Error>> ChangeOrderStatus(OrderDocument currentOrder, CampaignDocument currentCampaign, SubmitChangeOrderStatusBase submitChangeOrderStatusBase, OrderModificationPartner orderModificationModel, string partnerCode)
		{
			ArgumentNullException.ThrowIfNull(currentOrder);

			ArgumentNullException.ThrowIfNull(currentCampaign);

			List<PartnerCommunicator.Abstractions.Models.Error> result = null;
			bool processResult = false;
			var customAttributes = currentCampaign.I18NItems?.FirstOrDefault()?.Car?.CustomAttributes;
			var campaignInfo = new CampaignInfo(currentCampaign.CampaignId, currentCampaign.CountrySource, currentCampaign.Id, partnerCode, customAttributes);
			//Is there any implementation
			if (submitChangeOrderStatusBase != null)
			{
				submitChangeOrderStatusBase.WriteLogEvent += WriteLogHandler;
				var changeOrderStatusInfo = new ChangeOrderStatusInfo(orderModificationModel.MarketplaceOrderId, orderModificationModel.OrderStatus, campaignInfo, currentOrder.CustomAttributes);
				try
				{
					processResult = await submitChangeOrderStatusBase.ChangeOrderStatus(changeOrderStatusInfo);
					result = submitChangeOrderStatusBase.Errors;
				}
				catch (CommunicationException ex)
				{
					return ProcessCommunicationException(orderModificationModel, ex, "ChangeOrderStatus");
				}

				catch (Exception ex)
				{
					return ProcessGenericException(orderModificationModel, ex, "ChangeOrderStatus");
				}
				result = ProcessResult(processResult, orderModificationModel.MarketplaceOrderId, orderModificationModel.MarketplaceId, submitChangeOrderStatusBase);
			}
			else
			{
				//If there is no factory to change the order status, it's ok
				processResult = true;
			}
			if (processResult)
			{
				await FinishChangeOrderStatus(currentOrder, orderModificationModel, partnerCode);
			}
			return result;
		}
		/// <summary>
		/// Finish change order status, store the new status in cosmos
		/// </summary>
		/// <param name="currentOrder"></param>
		/// <param name="orderModificationModel"></param>
		/// <param name="partnerCode"></param>
		/// <returns></returns>
		private async Task FinishChangeOrderStatus(OrderDocument currentOrder, OrderModificationPartner orderModificationModel, string partnerCode)
		{
			//If everything is ok, we change the order status locally
			try
			{
				//Encrypt data before return it
				currentOrder = OrderEncrypter.EncryptOrder(currentOrder);
				await _ordersCosmosRepository.UpdateList(new List<OrderDocument>() { currentOrder }, new StringBuilder());
			}
			catch (Exception ex)
			{
				_logService.WriteLog("SubmitOrderFeed", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error storing the order status {orderModificationModel.MarketplaceOrderId} {partnerCode} {orderModificationModel.OrderStatus}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
		}

		private void WriteLogHandler(object sender, LogInfoArgs e)
		{
			_logService.WriteLog(e.EntityId, (!string.IsNullOrWhiteSpace(e.ExceptionMessage) ? LogCodes.Warning : LogCodes.SubmitChangeOrderStatusFeeds), errorDescription: $"{e.ActionType} - {e.Description}", receivedjson: e.ReceivedJSON, exceptionMessage: e.ExceptionMessage);
		}
		private void WriteLogHandlerCloseOp(object sender, LogInfoArgs e)
		{
			_logService.WriteLog(e.EntityId, (!string.IsNullOrWhiteSpace(e.ExceptionMessage) ? Omega.Business.Base.Enums.LogCodes.Warning : LogCodes.SubmitCampaignCloseOperationFeeds), errorDescription: $"{e.ActionType} - {e.Description}", receivedjson: e.ReceivedJSON, exceptionMessage: e.ExceptionMessage);
		}

		/// <summary>
		/// Send close operation
		/// If is LDA type, get the insuranceReference value and send Omega the poliza number thought the Omega API
		/// Store the close information, insuranceReference and new order status
		/// </summary>
		/// <param name="currentOrder"></param>
		/// <param name="currentCampaign"></param>
		/// <param name="closeOp"></param>
		/// <param name="order"></param>
		/// <param name="submission"></param>
		/// <param name="partnerCode"></param>
		/// <returns></returns>
		internal protected virtual async Task<List<PartnerCommunicator.Abstractions.Models.Error>> DeliveryOrder(OrderDocument currentOrder, CampaignDocument currentCampaign, SubmitCloseOperationBase closeOp, OrderModificationPartner order, SubmissionDocument submission, string partnerCode)
		{
			List<PartnerCommunicator.Abstractions.Models.Error> result = null;
			bool processResult = false;
			var customAttributes = currentCampaign.I18NItems?.FirstOrDefault()?.Car?.CustomAttributes;
			var campaignInfo = new CampaignInfo(currentCampaign.CampaignId, currentCampaign.CountrySource, currentCampaign.Id, partnerCode, customAttributes);
			var closeOperationInfo = new CloseOperationInfo(order.MarketplaceOrderId, campaignInfo, order.ContractId, order.VehicleReadinessDate, order.NumberPlate, order.IBAN, currentOrder.CustomAttributes);
			//Is there any implementation
			if (closeOp != null)
			{
				closeOp.WriteLogEvent += WriteLogHandlerCloseOp;
				try
				{
					processResult = await CloseOperation(closeOp, closeOperationInfo);
					result = closeOp.Errors;
				}
				catch (CloseOperationException ex)
				{
					return await ProcessCloseOperationException(order, ex);
				}
				catch (CommunicationException ex)
				{
					return ProcessCommunicationException(order, ex, "DeliveryOrder");
				}
				catch (Exception ex)
				{
					return ProcessGenericException(order, ex, "DeliveryOrder");
				}
				result = ProcessResult(processResult, order.InternalOmegaId, order.MarketplaceId, closeOp);
			}
			else
			{
				processResult = true;
			}
			if (processResult)
			{
				await FinishDeliveryOrder(currentOrder, closeOp, order, partnerCode, closeOperationInfo);
			}
			return result;
		}

		internal protected virtual async Task<bool> CloseOperation(SubmitCloseOperationBase closeOp, CloseOperationInfo closeOperationInfo)
		{
			return await closeOp.CloseOperation(closeOperationInfo);
		}

		/// <summary>
		/// Process close operation exception, save the error to retry and return a new error with the detail
		/// </summary>
		/// <param name="order"></param>
		/// <param name="ex"></param>
		/// <returns></returns>
		private async Task<List<PartnerCommunicator.Abstractions.Models.Error>> ProcessCloseOperationException(OrderModificationPartner order, CloseOperationException ex)
		{
			//Save the error to try it again
			await SaveCloseErrorToCosmos(ex.Message, ex.PartnerCode, ex.OperationObject, ex.Response);
			return new List<PartnerCommunicator.Abstractions.Models.Error>()
			{
				new PartnerCommunicator.Abstractions.Models.Error()
				{
					Description=$"Close Operation Error - Processing order {order.MarketplaceOrderId} in {order.MarketplaceId}: {ex.Message}",
					ErrorType=PartnerCommunicator.Abstractions.Models.Error.Type.Error
				}
			};
		}

		private List<PartnerCommunicator.Abstractions.Models.Error> ProcessGenericException(OrderModificationPartner order, Exception ex, string process)
		{
			_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Marketplace order id: {order.MarketplaceOrderId} - Error {process}. Order status {order.OrderStatus}: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			return new List<PartnerCommunicator.Abstractions.Models.Error>()
			{
				new PartnerCommunicator.Abstractions.Models.Error()
				{
					Description=$"Generic Error ({process})- Processing order {order.MarketplaceOrderId} in {order.MarketplaceId}",
					ErrorType=PartnerCommunicator.Abstractions.Models.Error.Type.Error
				}
			};
		}

		private List<PartnerCommunicator.Abstractions.Models.Error> ProcessCommunicationException(OrderModificationPartner order, CommunicationException ex, string process)
		{
			_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"COMMUNICATION ERROR - Error calling to marketplace - Marketplace order id: {order.MarketplaceOrderId} - Error {process}: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			return new List<PartnerCommunicator.Abstractions.Models.Error>()
			{
				new PartnerCommunicator.Abstractions.Models.Error()
				{
					Description = $"Communication Error ({process}) - Processing order {order.MarketplaceOrderId} in {order.MarketplaceId}: {ex.Message}",
					ErrorType=PartnerCommunicator.Abstractions.Models.Error.Type.Error
				}
			};
		}

		/// <summary>
		/// Finish delivery order, if it's ok, send the insurance reference to Omega and update in cosmos the info
		/// </summary>
		/// <param name="currentOrder"></param>
		/// <param name="closeOp"></param>
		/// <param name="order"></param>
		/// <param name="partnerCode"></param>
		/// <param name="closeOperationInfo"></param>
		/// <returns></returns>
		private async Task FinishDeliveryOrder(OrderDocument currentOrder, SubmitCloseOperationBase closeOp, OrderModificationPartner order, string partnerCode, CloseOperationInfo closeOperationInfo)
		{
			string insuranceReference = string.Empty;
			switch (closeOp)
			{
				//When is LDA we have a CloseOperationResponse
				case SubmitCloseOperationBase c when c is SubmitCloseOperation:

					insuranceReference = (c as SubmitCloseOperation).CloseOperationResponse?.Poliza;
					FillLDAOrderToUpdate(currentOrder, closeOperationInfo, insuranceReference);

					//Patch Order to Omega - If wrong is controlled internally
					if (await PatchOrderToOmegaApi(order, insuranceReference))
					{
						_logService.WriteLog("CloseOperation", LogCodes.SubmitCampaignCloseOperationFeeds, errorDescription: $"Patch sent to omega successfully. Order {order.MarketplaceOrderId} InsuranceReference {insuranceReference}", receivedjson: JsonConvert.SerializeObject(order));
					}
					break;
			}
			//Update in cosmos info - If wrong is controlled internally
			try
			{
				//Encrypt before saving
				currentOrder = OrderEncrypter.EncryptOrder(currentOrder);
				await _ordersCosmosRepository.UpdateList(new List<OrderDocument>() { currentOrder }, new StringBuilder());
			}
			catch (Exception ex)
			{
				_logService.WriteLog("SubmitOrderFeed", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error storing the order status - close operation {closeOperationInfo.MarketplaceId} {partnerCode}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
		}

		/// <summary>
		/// Save the operation error in cosmos to retry manually
		/// </summary>
		/// <param name="error"></param>
		/// <param name="closeOperationInformation"></param>
		/// <param name="saveCloseError"></param>
		/// <returns></returns>
		private async Task SaveCloseErrorToCosmos(string error, string partnerCode, object closeOperationInformation, dynamic saveCloseError)
		{
			OperationErrorDocument operationError = new OperationErrorDocument
			{
				PartnerCode = partnerCode,
				Id = Guid.NewGuid().ToString(),
				ErrorDescription = error,
				DateOperationError = DateTime.Now,
				OperationObject = closeOperationInformation,
				Type = "CloseOperationInformation",
				Response = saveCloseError
			};
			try
			{
				await _closeOperationInfoRepository.AddAsync(operationError);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("SaveCloseErrorToCosmos", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Save Close Operation Info Error", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
		}
		/// <summary>
		/// Fill fields to store locally after closing 
		/// </summary>
		/// <param name="currentOrder"></param>
		/// <param name="closeOperationInfo"></param>
		/// <param name="poliza"></param>
		private static void FillLDAOrderToUpdate(OrderDocument currentOrder, CloseOperationInfo closeOperationInfo, string poliza)
		{
			//In LDA the order status change to:
			currentOrder.OrderStatus = OrderStatus.DeliveryDateConfirmed.ToString();
			//We store the insurance reference too
			currentOrder.InsuranceReference = poliza;
			//We store the close operation sent  
			currentOrder.ContractId = closeOperationInfo.ContractId;
			currentOrder.NumberPlate = closeOperationInfo.NumberPlate;
			currentOrder.DeliveredDate = closeOperationInfo.DeliveredDate;
			currentOrder.IBAN = closeOperationInfo.IBAN;
		}
	}
}

Y estos son los tests que hay:


using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDbServices.Interfaces;
using FluentAssertions;
using Infrastructure;
using Microsoft.Extensions.Options;
using Moq;
using Newtonsoft.Json;
using Omega.Business.Partner.Models.Order;
using OmegaCommunicator;
using OmegaPartnerAPI.Models;
using OmegaPartnerAPI.Services;
using OmegaPartnerAPI_Controllers_Test.Factories;
using OmegaPartnerAPI_Services.Test.Factories;
using PartnerCommunicator.Abstractions.InfoModels;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Operations;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OperationErrorRepository;
using RepositoryCosmosDB.OrdersRepository;
using RepositoryCosmosDB.SubmissionRepository;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Xunit;

namespace OmegaPartnerAPI_Services.Test
{
	[Trait("Level", "L0")]
	[ExcludeFromCodeCoverage]
	public class SubmitOrderFeedsServiceUnitTest_L0
	{
		private readonly Mock<IOrdersCosmosRepository> _ordersCosmosRepository;
		private readonly Mock<ICampaignCosmosRepository> _campaignCosmosRepository;
		private readonly Mock<IPlasmaLogger> _logService;

		private IOptions<PartnerGlobalSettings> _partnerGlobalSettings;
		protected readonly Mock<IOperationErrorRepository> _closeOperationInfoRepository;
		private readonly Mock<IHttpClientFactory> _httpClientFactory;
		private readonly Mock<IPartnerService> _partnerService;
		private readonly Mock<IOmegaServiceCommunicator> _omegaServiceCommunicator;

		protected readonly Mock<ISubmissionCosmosRepository> _submissionCosmosRepository;
		protected IOptions<ServiceSettings> _serviceSettings;
		private readonly Mock<SubmitFeedsOrderService> _submitFeedsOrderService;

		public SubmitOrderFeedsServiceUnitTest_L0()
		{
			_ordersCosmosRepository = new Mock<IOrdersCosmosRepository>();
			_campaignCosmosRepository = new Mock<ICampaignCosmosRepository>();
			_submissionCosmosRepository = new Mock<ISubmissionCosmosRepository>();
			_logService = new Mock<IPlasmaLogger>();
			_closeOperationInfoRepository = new Mock<IOperationErrorRepository>();
			_httpClientFactory = new Mock<IHttpClientFactory>();
			_partnerService = new Mock<IPartnerService>();
			_omegaServiceCommunicator = new Mock<IOmegaServiceCommunicator>();

			FillSettings();

			_submitFeedsOrderService = new Mock<SubmitFeedsOrderService>(_ordersCosmosRepository.Object, _campaignCosmosRepository.Object, _serviceSettings, _submissionCosmosRepository.Object, _logService.Object, _partnerGlobalSettings, _closeOperationInfoRepository.Object, _httpClientFactory.Object, _partnerService.Object, _omegaServiceCommunicator.Object)
			{
				CallBase = true
			};

			_logService.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Log Not executed");
			_submitFeedsOrderService.Setup(x => x.SaveSubmission(It.IsAny<SubmissionDocument>())).Returns(Task.CompletedTask).Verifiable("Save Submission Not executed");

			_httpClientFactory.Setup(x => x.CreateClient(It.IsAny<string>())).Returns(new HttpClient());
		}

		private void FillSettings()
		{
			_serviceSettings = Options.Create(SettingsFactory.GetServiceSettings());
			_partnerGlobalSettings = Options.Create(SettingsFactory.GetPartnerGlobalSettings());
		}

		[Fact]
		public async Task SubmitOrderFeed_WhithIncorrectJson_have_not_Submission()
		{
			//ARRANGE
			string jsonOrders = null;
			string owner = null;

			//ACT
			var result = await _submitFeedsOrderService.Object.SubmitOrderFeed(jsonOrders, owner, "LDA");

			//ASSERT
			result.Should().BeNull();
			_logService.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_submitFeedsOrderService.Verify(x => x.ProcessSubmissionOrder(It.IsAny<OrderModificationPartner>(), It.IsAny<SubmissionDocument>(), owner, It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.SaveSubmission(It.IsAny<SubmissionDocument>()), Times.Once);
		}

		[Fact]
		public async Task SubmitOrderFeed_WhithEmpty_have_not_Submission()
		{
			//ARRANGE
			var jsonOrders = "";
			string owner = null;

			//ACT
			var result = await _submitFeedsOrderService.Object.SubmitOrderFeed(jsonOrders, owner, "LDA");

			//ASSERT
			result.Should().BeNull();
			_logService.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.ProcessSubmissionOrder(It.IsAny<OrderModificationPartner>(), It.IsAny<SubmissionDocument>(), owner, It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.SaveSubmission(It.IsAny<SubmissionDocument>()), Times.Never);

		}

		[Fact]
		public async Task SubmitOrderFeed_WhithInternalIdNull_have_not_Submission()
		{
			//ARRANGE
			var orders = OrderFactory.GetOrderModificationPartners();
			orders.ForEach(x => x.InternalOmegaId = null);
			string jsonOrders = JsonConvert.SerializeObject(orders);
			string owner = null;

			//ACT
			var result = await _submitFeedsOrderService.Object.SubmitOrderFeed(jsonOrders, owner, "LDA");

			//ASSERT
			result.Should().BeNull();
			_logService.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_submitFeedsOrderService.Verify(x => x.ProcessSubmissionOrder(It.IsAny<OrderModificationPartner>(), It.IsAny<SubmissionDocument>(), owner, It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.SaveSubmission(It.IsAny<SubmissionDocument>()), Times.Never);
		}

		[Fact]
		public async Task SubmitOrderFeed_WhithCorrect_ShouldWork()
		{
			//ARRANGE
			string jsonOrders = JsonConvert.SerializeObject(OrderFactory.GetOrderModificationPartners());
			string owner = "ES";

			_submitFeedsOrderService.Setup(x => x.ProcessSubmissionOrder(It.IsAny<OrderModificationPartner>(), It.IsAny<SubmissionDocument>(), owner, It.IsAny<string>())).ReturnsAsync(new List<Error>());

			//ACT
			var result = await _submitFeedsOrderService.Object.SubmitOrderFeed(jsonOrders, owner, "LDA");

			//ASSERT
			result.Should().NotBeNullOrEmpty();
		}

		[Fact]
		public async Task SubmitOrderFeed_WhithErrors_ShouldWork()
		{
			//ARRANGE
			string jsonOrders = JsonConvert.SerializeObject(OrderFactory.GetOrderModificationPartners());
			string owner = "ES";

			_submitFeedsOrderService.Setup(x => x.ProcessSubmissionOrder(It.IsAny<OrderModificationPartner>(), It.IsAny<SubmissionDocument>(), owner, It.IsAny<string>())).ReturnsAsync(new List<Error>() { new Error("Error", Error.Type.Error) });
			_submitFeedsOrderService.Setup(x => x.SaveSubmission(It.IsAny<SubmissionDocument>())).Returns(Task.CompletedTask);

			//ACT
			var result = await _submitFeedsOrderService.Object.SubmitOrderFeed(jsonOrders, owner, "LDA");

			//ASSERT
			result.Should().NotBeNullOrEmpty();
		}

		[Fact]
		public async Task PatchOrderToOmegaApi_WithData_ShouldWork()
		{
			//ARRANGE
			string poliza = "1234";
			OrderModificationPartner order = OrderFactory.GetOrderModificationPartners().First();

			_omegaServiceCommunicator.Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<string>())).Returns(Task.CompletedTask);

			//ACT
			var result = await _submitFeedsOrderService.Object.PatchOrderToOmegaApi(order, poliza);

			//ASSERT
			result.Should().BeTrue();
		}

		[Fact]
		public async Task ProcessSubmissionOrder_WithDataOrderValidated_ShouldWork()
		{
			//ARRANGE
			OrderModificationPartner orderModificationPartner = OrderFactory.GetOrderModificationPartners().First();
			SubmissionDocument submissionDocument = new SubmissionDocument();
			string owner = "ES";

			_ordersCosmosRepository.Setup(x => x.GetOrderByOrderMarketplaceId(It.IsAny<string>(), It.IsAny<string>())).Returns(new OrderDocument());
			_partnerService.Setup(x => x.GetPartnerByCode(It.IsAny<string>())).Returns(new PartnerDocument());
			_campaignCosmosRepository.Setup(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(new CampaignDocument());
			_submitFeedsOrderService.Setup(x => x.ChangeOrderStatus(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitChangeOrderStatusBase>(), orderModificationPartner, It.IsAny<string>())).ReturnsAsync(new List<Error>());

			//ACT
			var result = await _submitFeedsOrderService.Object.ProcessSubmissionOrder(orderModificationPartner, submissionDocument, owner, "LDA");

			//ASSERT
			result.Should().HaveCount(0);
			_partnerService.Verify(x => x.GetPartnerByCode(It.IsAny<string>()), Times.Once);
			_ordersCosmosRepository.Verify(x => x.GetOrderByOrderMarketplaceId(It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_campaignCosmosRepository.Verify(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_submitFeedsOrderService.Verify(x => x.ChangeOrderStatus(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitChangeOrderStatusBase>(), orderModificationPartner, It.IsAny<string>()), Times.Once);
			_submitFeedsOrderService.Verify(x => x.DeliveryOrder(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitCloseOperationBase>(), orderModificationPartner, It.IsAny<SubmissionDocument>(), It.IsAny<string>()), Times.Never);
		}

		[Fact]
		public async Task ProcessSubmissionOrder_WithDataOrderDeliveryDateConfirmed_ShouldWork()
		{
			//ARRANGE
			OrderModificationPartner orderModificationPartner = OrderFactory.GetOrderModificationPartners().First();
			orderModificationPartner.OrderStatus = "DeliveryDateConfirmed";
			SubmissionDocument submissionDocument = new SubmissionDocument();
			string owner = "ES";

			_ordersCosmosRepository.Setup(x => x.GetOrderByOrderMarketplaceId(It.IsAny<string>(), It.IsAny<string>())).Returns(new OrderDocument());
			_partnerService.Setup(x => x.GetPartnerByCode(It.IsAny<string>())).Returns(new PartnerDocument());
			_campaignCosmosRepository.Setup(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(new CampaignDocument());
			_submitFeedsOrderService.Setup(x => x.DeliveryOrder(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitCloseOperationBase>(), orderModificationPartner, It.IsAny<SubmissionDocument>(), It.IsAny<string>())).ReturnsAsync(new List<Error>());

			//ACT
			var result = await _submitFeedsOrderService.Object.ProcessSubmissionOrder(orderModificationPartner, submissionDocument, owner, "LDA");

			//ASSERT
			result.Should().HaveCount(0);
			_partnerService.Verify(x => x.GetPartnerByCode(It.IsAny<string>()), Times.Once);
			_ordersCosmosRepository.Verify(x => x.GetOrderByOrderMarketplaceId(It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_campaignCosmosRepository.Verify(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_submitFeedsOrderService.Verify(x => x.ChangeOrderStatus(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitChangeOrderStatusBase>(), orderModificationPartner, It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.DeliveryOrder(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitCloseOperationBase>(), orderModificationPartner, It.IsAny<SubmissionDocument>(), It.IsAny<string>()), Times.Once);
		}

		[Fact]
		public async Task ProcessSubmissionOrder_WithDataOrderWrongStatus_ShouldReturnError()
		{
			//ARRANGE
			OrderModificationPartner orderModificationPartner = OrderFactory.GetOrderModificationPartners().First();
			orderModificationPartner.OrderStatus = "WrongStatus";
			SubmissionDocument submissionDocument = new SubmissionDocument();
			string owner = "ES";

			//ACT
			var result = await _submitFeedsOrderService.Object.ProcessSubmissionOrder(orderModificationPartner, submissionDocument, owner, "LDA");

			//ASSERT
			result.Should().HaveCount(1);
			_logService.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
			_partnerService.Verify(x => x.GetPartnerByCode(It.IsAny<string>()), Times.Never);
			_ordersCosmosRepository.Verify(x => x.GetOrderByOrderMarketplaceId(It.IsAny<string>(), It.IsAny<string>()), Times.Never);
			_campaignCosmosRepository.Verify(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.ChangeOrderStatus(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitChangeOrderStatusBase>(), orderModificationPartner, It.IsAny<string>()), Times.Never);
			_submitFeedsOrderService.Verify(x => x.DeliveryOrder(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<SubmitCloseOperationBase>(), orderModificationPartner, It.IsAny<SubmissionDocument>(), It.IsAny<string>()), Times.Never);
		}

		[Fact]
		public async Task ChangeOrderStatus_WithData_ShouldReturnNull()
		{
			//ARRANGE
			OrderDocument orderDocument = OrderFactory.GetBookingCosmos();
			string partnerCode = "LDA";
			CampaignDocument campaignDocument = CampaignFactory.GetCorrectCampaign("1234", DateTime.Now, 2018, "OPEL", "ASTRA", "Ranchera", "78", "1234");
			var _operationClient = new OperationsClientOrders(new PartnerDocument() { Code = partnerCode, Settings = new Dictionary<string, string>() { { "certificateName", "LDACertificate" } } }, _serviceSettings.Value, _partnerGlobalSettings.Value, _httpClientFactory.Object, false);
			SubmitChangeOrderStatusBase submitChangeOrderStatusBase = _operationClient?.GetFactory()?.GetSubmitChangeOrderStatusOperation();
			OrderModificationPartner orderModificationPartner = OrderFactory.GetOrderModificationPartners().First();


			_ordersCosmosRepository.Setup(x => x.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>())).ReturnsAsync(new List<OrderDocument>());

			//ACT
			var result = await _submitFeedsOrderService.Object.ChangeOrderStatus(orderDocument, campaignDocument, submitChangeOrderStatusBase, orderModificationPartner, partnerCode);


			//ASSERT
			result.Should().BeNull();
			_ordersCosmosRepository.Verify(x => x.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()), Times.Once);
		}

		[Fact]
		public void ChangeOrderStatus_WithNullChangeOrderStatus_ShouldThrowArgumentNullException()
		{
			//ARRANGE
			OrderDocument orderDocument = null;
			CampaignDocument campaignDocument = CampaignFactory.GetCorrectCampaign("1234", DateTime.Now, 2018, "OPEL", "ASTRA", "Ranchera", "78", "1234");
			SubmitChangeOrderStatusBase submitChangeOrderStatusBase = null;
			OrderModificationPartner orderModificationPartner = null;
			string partnerCode = "LDA";

			_ordersCosmosRepository.Setup(x => x.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>())).ReturnsAsync(new List<OrderDocument>());

			//ACT
			Func<Task> act = () => _submitFeedsOrderService.Object.ChangeOrderStatus(orderDocument, campaignDocument, submitChangeOrderStatusBase, orderModificationPartner, partnerCode);


			//ASSERT
			act.Should().ThrowAsync<Exception>();
			_ordersCosmosRepository.Verify(x => x.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()), Times.Never);
		}

		[Fact]
		public void ChangeOrderStatus_WithNullCampaign_ShouldThrowException()
		{
			//ARRANGE
			OrderDocument orderDocument = null;
			CampaignDocument campaignDocument = null;
			SubmitChangeOrderStatusBase submitChangeOrderStatusBase = null;
			OrderModificationPartner orderModificationPartner = null;
			string partnerCode = "LDA";

			//ACT
			Func<Task> act = () => _submitFeedsOrderService.Object.ChangeOrderStatus(orderDocument, campaignDocument, submitChangeOrderStatusBase, orderModificationPartner, partnerCode);

			//ASSERT
			act.Should().ThrowAsync<Exception>();
			_ordersCosmosRepository.Verify(x => x.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()), Times.Never);
		}

		[Fact]
		public async Task DeliveryOrder_WithGoodData_ShouldWork()
		{
			//ARRANGE
			string partnerCode = "LDA";
			OrderDocument currentOrder = OrderFactory.GetBookingCosmos();
			CampaignDocument currentCampaign = CampaignFactory.GetCorrectCampaign("1234", DateTime.Now, 2018, "OPEL", "ASTRA", "Ranchera", "78", "1234");
			var _operationClient = new OperationsClientOrders(new PartnerDocument() { Code = partnerCode, Settings = new Dictionary<string, string>() { { "certificateName", "LDACertificate" } } }, _serviceSettings.Value, _partnerGlobalSettings.Value, _httpClientFactory.Object, false);
			SubmitCloseOperationBase closeOp = _operationClient?.GetFactory()?.GetCloseOperationOperation();
			OrderModificationPartner order = OrderFactory.GetOrderModificationPartners().First();
			SubmissionDocument submission = new SubmissionDocument();

			_submitFeedsOrderService.Setup(x => x.CloseOperation(It.IsAny<SubmitCloseOperationBase>(), It.IsAny<CloseOperationInfo>())).ReturnsAsync(true);

			//ACT
			var result = await _submitFeedsOrderService.Object.DeliveryOrder(currentOrder, currentCampaign, closeOp, order, submission, partnerCode);

			//ASSERT
			result.Should().BeNull();
		}

		[Fact]
		public void DeliveryOrder_WithNullCampaign_ShouldThrowException()
		{
			//ARRANGE
			OrderDocument currentOrder = null;
			CampaignDocument currentCampaign = null;
			SubmitCloseOperationBase closeOp = null;
			OrderModificationPartner order = null;
			SubmissionDocument submission = null;
			string partnerCode = "LDA";


			//ACT
			Func<Task> act = () => _submitFeedsOrderService.Object.DeliveryOrder(currentOrder, currentCampaign, closeOp, order, submission, partnerCode);

			//ASSERT
			act.Should().ThrowAsync<Exception>();
			_ordersCosmosRepository.Verify(x => x.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()), Times.Never);
		}
	}
}

¿qué falta por cubrir?
Mi jefe me pide que cubra los siguientes métodos:
SaveCloseErrorToCosmos,ProcessCommunicationException,ProcessGenericException,ProcessCloseOperationException