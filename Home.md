Ahora tengo esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using Ald.Omega.UrlShortenerSmsServices.Abstractions.Exceptions;
using Infrastructure;
using Infrastructure.Exceptions;
using Newtonsoft.Json;
using Omega.Business.Models.Order;
using Omega.Business.Models.Order.Patch;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using static Infrastructure.InfrastructureConstants;
using Infraestructure.Enums;
using Ald.Omega.Dispatcher.Application.Results;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase;
using Ald.Omega.Dispatcher.Domain.DataEntities;
using Omega.Business.Enums;

namespace Ald.Omega.Dispatcher.Application.Services
{
    /// <summary>
    /// Service for order APIs
    /// </summary>
    public partial class OrderService
    {
        /// <summary>
        /// Process a patch operation of an order by the partner
        /// Build HandleModifiedFields
        /// Send by service bus the fields modified by the partner
        /// </summary>        
        /// <param name="command"></param>
        /// <returns></returns>
        public async Task<ProcessResult> PatchOrderFromPartner(string owner, OrderPatchCommandBase orderSQL, Dictionary<string, string> olderValues, OrderReturnInfoSQL orderReturnInfoSQL)
        {
            CheckPatchParameters(owner, orderSQL, olderValues);
            return await PatchOrderAux(partnerAction: true, orderSQL, owner, olderValues, orderReturnInfoSQL);
        }
        private static void CheckPatchParameters(string country, OrderPatchCommandBase orderSQL, Dictionary<string, string> olderValues)
        {
            if (string.IsNullOrWhiteSpace(country))
            {
                throw new ArgumentException($"'{nameof(country)}' cannot be null or whitespace", nameof(country));
            }
            if (orderSQL is OrderCountryPatchCommand countryPatch)
            {
                if (countryPatch.CustomerInformation == null)
                {
                    throw new ArgumentException(nameof(countryPatch.CustomerInformation));
                }
            }

            if (olderValues is null)
            {
                throw new ArgumentException(nameof(olderValues));
            }
        }
        /// <summary>
        /// Process a patch operation of an order by the country
        /// </summary>
        /// <param name="orderSQL"></param>     
        /// <param name="olderStatus">Older status</param>
        /// <returns></returns>
        public async Task<ProcessResult> PatchOrder(OrderCountryPatchCommand orderSQL)
        {
            if (orderSQL is null)
            {
                throw new ArgumentNullException(nameof(orderSQL));
            }
            if (string.IsNullOrEmpty(orderSQL.OldOrderStatus))
            {
                throw new ArgumentException($"'{nameof(orderSQL.OldOrderStatus)}' cannot be null or empty", nameof(orderSQL.OldOrderStatus));
            }
            Dictionary<string, string> olderValues = new Dictionary<string, string>()
            {
                { nameof(OrderModel.OrderStatus),orderSQL.OldOrderStatus}
            };
            return await PatchOrderAux(partnerAction: false, orderSQL, olderValues: olderValues);
        }

		/// <summary>
		/// 
		/// </summary>
		/// <param name="partnerAction"></param>
		/// <param name="orderSQL"></param>
		/// <param name="owner"></param>
		/// <param name="olderValues"></param>
		/// <param name="orderReturnInfoSQL"></param>
		/// <returns></returns>
		private async Task<ProcessResult> PatchOrderAux(bool partnerAction, OrderPatchCommandBase orderCommand, string owner = "", Dictionary<string, string> olderValues = null, OrderReturnInfoSQL orderReturnInfoSQL = null)
        {
            List<string> modifiedFieldsSB = null;
            string textToLog = null;
            OrderStatusEnum newStatusE;
            OrderStatusEnum olderStatusE;
            var olderStatus = olderValues.ContainsKey(nameof(OrderModel.OrderStatus)) ? olderValues[nameof(OrderModel.OrderStatus)] : orderCommand.OrderStatus;
            var newStatus = orderCommand.OrderStatus;
            if (string.IsNullOrWhiteSpace(newStatus))
            {
                return new ProcessResult(ResultCodes.BadRequest, "Wrong Status");
            }
            try
            {
                newStatusE = OrderStatusEnum.New(newStatus);
                olderStatusE = OrderStatusEnum.New(olderStatus);
            }
            catch (NotImplementedException)
            {
                return new ProcessResult(ResultCodes.BadRequest, $"Invalid status {newStatus}");
            }
            if (partnerAction)
            {
                modifiedFieldsSB = HandleModifiedFields(owner, orderCommand as OrderPartnerPatchCommand, partnerAction, olderStatus, olderValues, orderReturnInfoSQL, out textToLog);
            }

            ProcessResult result;
            //The status is the same. We can set information too in this case
            if (orderCommand.IsPartnerOrder)
            {
                result = await ProcessPartnerOrder(newStatusE, orderCommand, olderStatus, partnerAction, modifiedFieldsSB);
            }
            else
            {
                result = await MarketplaceOrder(newStatusE, orderCommand, olderStatus, modifiedFieldsSB);
            }

            if (modifiedFieldsSB?.Any() ?? false)
            {
                _plasmaLogger.WriteLog(null, LogCodes.OrderStatusUpdate, errorDescription: textToLog);
                await SendSBMessageAsync(orderCommand, modifiedFieldsSB);
            }
            return result;
        }
        /// <summary>
        /// Fill the modified fields to send in the SB message
        /// Order Status
        /// Term in months
        /// MonthFee
        /// Return Info
        /// Insurance Reference
        /// </summary>
        /// <param name="country"></param>
        /// <param name="orderSQL"></param>
        /// <param name="partnerAction"></param>
        /// <param name="olderStatus"></param>
        /// <param name="olderValues"></param>
        /// <param name="oldOrderReturnInfo"></param>
        /// <param name="textToLog"></param>
        /// <returns>The modified fields</returns>
        protected internal virtual List<string> HandleModifiedFields(string country, OrderPartnerPatchCommand orderSQL, bool partnerAction, string olderStatus, Dictionary<string, string> olderValues, OrderReturnInfoSQL oldOrderReturnInfo, out string textToLog)
        {
            textToLog = string.Empty;

            if (!partnerAction)
            {
                return new List<string>();
            }

            try
            {
                var marketplaceId = _orderRepository.GetOrderMarketplace(orderSQL.Id);
                if (marketplaceId == null)
                {
                    _plasmaLogger.WriteLog(((orderSQL?.Id) ?? 0).ToString(), LogCodes.Error, errorDescription: $"marketplace null for the order {orderSQL?.Id}");
                    throw new Exception($"marketplace null for the order {orderSQL?.Id}");
                }
                return _modifiedFieldsClient.GetFactory(marketplaceId).CreateModifiedFields(country, out textToLog, olderValues, olderStatus, oldOrderReturnInfo, orderSQL.InsuranceReference, orderSQL.TermInMonths, orderSQL.MonthFee, orderSQL.OrderStatus, orderSQL.ReturnInformation);
            }
            catch(Exception ex)
            {
                _plasmaLogger.WriteLog(((orderSQL?.Id)??0).ToString(), LogCodes.Error,errorDescription:$"Error getting the order marketplace for the order {orderSQL?.Id}",exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        private ProcessResult PendingSignature(OrderCountryPatchCommand orderCountryPatchCommand)
        {
            string stockWarning = string.Empty;
            var status = OrderStatusEnum.New(orderCountryPatchCommand.OrderStatus);
            RequestTypeEnum requestType = RequestTypeEnum.ChangeOrderStatus;
            try
            {
                var changeOrderInfo = new OrderChangeInfo(false, requestType, null);
                _orderRepository.ManageChangeOrderStatus(new Ald.Omega.Dispatcher.Domain.DataEntities.OrderPatchBase(orderCountryPatchCommand.Id), out stockWarning, changeOrderInfo, "PendingSignature", $"Pending Signature. New status {status}", OrderStatusEnum.PendingSignature);

                if (changeOrderInfo.WarningRequest)
                {
                    _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
                }
            }
            catch (Exception ex) when (ex is InitialStockException ||
                              ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderCountryPatchCommand.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Error, string.Empty, $"Pending signature - Order: {orderCountryPatchCommand.OmegaId}.", CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.InternalError, "Internal error. Error accepting credit risk from denied");
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Warning, errorDescription: $"Update stock error {stockWarning} ");
            }
            return new ProcessResult(ResultCodes.Ok, "Patch processed successfully");
        }
        private async Task<ProcessResult> ProcessOrderGeneric(OrderStatusEnum newStatusE, OrderPatchCommandBase orderPatchCommand, string olderStatus, bool partnerOrder, bool partnerAction, List<string> modifiedFieldsSB = null)
        {
            string note = partnerAction ? "Order cancelled by the partner" : "Order cancelled by the country";
            EmailSQLData email;
            OrderEmailData orderEmail = null;
            if (newStatusE.ToString() == olderStatus)
            {
                return ChangeOrderStatus(orderPatchCommand, olderStatus, partnerAction: partnerAction, partnerOrder: orderPatchCommand.IsPartnerOrder, modifiedFieldsSB);
            }

            switch (newStatusE)
            {
                //The local contract URL must be included
                case OrderStatusEnum o when o == OrderStatusEnum.Validated:
                    return await ValidateOrderAsync(orderPatchCommand as OrderCountryPatchCommand);

                case OrderStatusEnum o when o == OrderStatusEnum.PendingSignature:
                    return PendingSignature(orderPatchCommand as OrderCountryPatchCommand);

                //Create request to change the status in the marketplace
                case OrderStatusEnum o when o == OrderStatusEnum.Delivered:
                    return DeliverPartnerOrder(orderPatchCommand as OrderCountryPatchCommand);

                //Create request to change the status in the marketplace
                //In both status the information VehicleReadinessDate, platenumber, iban, estimateddeliverydate, contractId can be provided
                case OrderStatusEnum o when o == OrderStatusEnum.DeliveryDateConfirmed ||
                o == OrderStatusEnum.ConfirmedToCustomer:
                    return DispatchOrder(orderPatchCommand, o, partnerOrder, partnerAction);
                //Create request to change the status in the marketplace
                case OrderStatusEnum o when o == OrderStatusEnum.DeniedCRA:
                    (email, orderEmail) = await GenerateDeniedCRAEmail(orderPatchCommand as OrderCountryPatchCommand);
                    return RejectOrder(new OrderRejectCommand(orderPatchCommand.Id, orderPatchCommand.OmegaId, orderPatchCommand.OrderStatus, (orderPatchCommand as OrderCountryPatchCommand).CancelationReason), email: email, partnerAction: partnerAction, note: note, orderEmail: orderEmail);
                //Create request to cancel the order in the marketplace
                case OrderStatusEnum o when o == OrderStatusEnum.CancelledAfterDispatched:
                case OrderStatusEnum o2 when
                o2 == OrderStatusEnum.RejectedbyALD ||
                o2 == OrderStatusEnum.RejectedbyMarketplace ||
                o2 == OrderStatusEnum.RejectedbyCustomer ||
                o2 == OrderStatusEnum.RejectedbyTime ||
                o2 == OrderStatusEnum.RejectedByNoStock:
                    string cancellationReason = string.Empty;
                    if (orderPatchCommand is OrderCountryPatchCommand countryPatch)
                    {
                        cancellationReason = countryPatch.CancelationReason;
                    }
                    (email, orderEmail) = await GenerateCancelOrderEmail(orderPatchCommand);
                    return RejectOrder(new OrderRejectCommand(orderPatchCommand.Id, orderPatchCommand.OmegaId, orderPatchCommand.OrderStatus, cancellationReason), olderStatus, email: email, partnerAction: partnerAction, note: note, orderEmail: orderEmail);

                case OrderStatusEnum o when o == OrderStatusEnum.Refunded:
                    return RefundOrder(orderPatchCommand as OrderCountryPatchCommand);

                case OrderStatusEnum o when o == OrderStatusEnum.AcceptedCRA:
                    return AcceptCRA(orderPatchCommand as OrderCountryPatchCommand, olderStatus, partnerAction: partnerAction, partnerOrder: partnerOrder);

                default:
                    //By default, register the action over the order
                    return ChangeOrderStatus(orderPatchCommand, olderStatus, partnerAction: partnerAction, partnerOrder: partnerOrder);
            }

        }
        /// <summary>
        /// Process partner order action
        /// </summary>
        /// <param name="newStatusE"></param>
        /// <param name="orderPatchCommand"></param>
        /// <param name="olderStatus"></param>
        /// <param name="partnerAction">The action comes from the partner? -> if not, send request to the partner</param>
        /// <param name="modifiedFieldsSB"></param>
        /// <returns></returns>
        protected internal async virtual Task<ProcessResult> ProcessPartnerOrder(OrderStatusEnum newStatusE, OrderPatchCommandBase orderPatchCommand, string olderStatus, bool partnerAction, List<string> modifiedFieldsSB = null)
        {
            return await ProcessOrderGeneric(newStatusE, orderPatchCommand, olderStatus, partnerOrder: true, partnerAction, modifiedFieldsSB);
        }
        /// <summary>
        /// Process marketplace order action
        /// </summary>
        /// <param name="newStatusE"></param>
        /// <param name="orderPatchCommand"></param>
        /// <param name="olderStatus"></param>
        /// <param name="modifiedFieldsSB"></param>
        /// <returns></returns>
        protected internal virtual async Task<ProcessResult> MarketplaceOrder(OrderStatusEnum newStatusE, OrderPatchCommandBase orderPatchCommand, string olderStatus, List<string> modifiedFieldsSB = null)
        {
            return await ProcessOrderGeneric(newStatusE, orderPatchCommand, olderStatus, partnerOrder: false, partnerAction: false, modifiedFieldsSB);
        }


        /// <summary>
        /// Change order status, when the status doesn't change or when it changes and no additional actions are required
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <param name="olderState"></param>
        /// <param name="partnerAction">It's a partner Action (the action comes from the partner)</param>
        /// <param name="partnerOrder">It's a partner order</param>
        /// <param name="modifiedFieldsSB"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult ChangeOrderStatus(OrderPatchCommandBase orderSQL, string olderState, bool partnerAction, bool partnerOrder, List<string> modifiedFieldsSB = null)
        {
            //PARTNER ORDER
            if (partnerOrder)
            {
                return ChangeOrderStatusPartner(orderSQL, olderState, partnerAction);
            }
            else
            {
                return ChangeOrderStatusMarketplace(orderSQL);
            }
        }
        /// <summary>
        /// Change the order status in the marketplace (no partner)
        /// </summary>
        /// <param name="orderCountryPatchCommand"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult ChangeOrderStatusMarketplace(OrderPatchCommandBase orderCountryPatchCommand)
        {
            try
            {
                OrderPatchDataBase data = FillOrderPatchDataBase(orderCountryPatchCommand);
                _orderRepository.ManageChangeOrderStatus(data, out string stockWarning, new OrderChangeInfo(partnerAction: false), source: "Country", "", OrderStatusEnum.New(orderCountryPatchCommand.OrderStatus));
                return new ProcessResult(ResultCodes.Ok, "Patch processed successfully");
            }
            catch (Exception ex) when (ex is InitialStockException ||
                             ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderCountryPatchCommand.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog("1", LogCodes.Error, string.Empty, $"{ex.Message} - Order: {orderCountryPatchCommand.OmegaId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.InternalError, "Error processing the status change request.");
            }
        }
        /// <summary>
        /// Change order status creating a request to denied credit or to alert about pending signature
        /// </summary>
        /// <param name="orderPatchCommand"></param>
        /// <param name="olderState"></param>
        /// <param name="partnerAction"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult ChangeOrderStatusPartner(OrderPatchCommandBase orderPatchCommand, string olderState, bool partnerAction)
        {
            string stockWarning = string.Empty;
            ResultCodes resultCode = ResultCodes.Ok;
            string description = "Patch processed successfully";
            OrderChangeInfo orderChangeInfo = null;
            var newStatus = OrderStatusEnum.New(orderPatchCommand.OrderStatus);
            string evolutionDescription = $"Status changed to {newStatus} by the country";
            string insuranceReference = string.Empty;
            bool generateRequest = false;
            if (olderState != orderPatchCommand.OrderStatus)
            {
                generateRequest = true;
            }
            else
            {
                //If is from partner and is LDA and the current status is delivery date confirmed and we don't have insurance reference, we try it again
                if (orderPatchCommand is OrderCountryPatchCommand countryPatch)
                {
                    insuranceReference = countryPatch.InsuranceReference;
                    //Same status but in LDA and status deliveryDateConfirmed and without insurance reference, resend request
                    if (olderState == orderPatchCommand.OrderStatus && ((orderPatchCommand.MarketplaceId == MarketplaceEnum.LDA.MarketplaceId) && (orderPatchCommand.OrderStatus == OrderStatusEnum.DeliveryDateConfirmed.ToString()) && (string.IsNullOrWhiteSpace(insuranceReference))))
                    {
                        generateRequest = true;
                    }
                }
            }
            orderChangeInfo = new OrderChangeInfo(partnerAction: partnerAction, generateRequest ? RequestTypeEnum.ChangeOrderStatus : null);
            bool result;
            OrderPatchDataBase data = FillOrderPatchDataBase(orderPatchCommand);
            try
            {
                result = _orderRepository.ManageChangeOrderStatus(data, out stockWarning, orderChangeInfo, "Country", evolutionDescription, OrderStatusEnum.New(orderPatchCommand.OrderStatus));
            }
            catch (Exception ex) when (ex is InitialStockException ||
                               ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderPatchCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderPatchCommand.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderPatchCommand.Id.ToString(), LogCodes.Error, "", $"Error updating the order {orderPatchCommand.Id} from partner action", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.InternalError, "");
            }
            if (!result)
            {
                return new ProcessResult(ResultCodes.BadRequest, "The new status of the order is not valid due to its current status.");
            }
            if (orderChangeInfo.WarningRequest)
            {
                _plasmaLogger.WriteLog(orderPatchCommand.Id.ToString(), LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(orderPatchCommand.Id.ToString(), LogCodes.StockControl, errorDescription: $"Update stock warning {stockWarning} ");
            }
            return new ProcessResult(resultCode, description);
        }

        private OrderPatchDataBase FillOrderPatchDataBase(OrderPatchCommandBase orderCountryPatchCommand)
        {
            OrderPatchDataBase data = null;
            if (orderCountryPatchCommand is OrderPartnerPatchCommand partnerPatchCommand)
            {
                data = new OrderPatchPartnerActionData(
                    partnerPatchCommand.Id,
                    partnerPatchCommand.OrderStatus,
                    partnerPatchCommand.OrderServiceBusInfo.PartnerOrderItemId,
                    partnerPatchCommand.ReturnInformation != null ? new OrderReturnInfoSQL(partnerPatchCommand.ReturnInformation.ReturnDate,
                    partnerPatchCommand.ReturnInformation.Address1,
                    partnerPatchCommand.ReturnInformation.Address2,
                    partnerPatchCommand.ReturnInformation.Address3,
                    partnerPatchCommand.ReturnInformation.Address4,
                    partnerPatchCommand.ReturnInformation.StateOrRegion,
                    partnerPatchCommand.ReturnInformation.Phone,
                    partnerPatchCommand.ReturnInformation.BusinessName,
                    partnerPatchCommand.ReturnInformation.City,
                    partnerPatchCommand.ReturnInformation.PostCode,
                    partnerPatchCommand.ReturnInformation.FulfilmentType,
                    partnerPatchCommand.ReturnInformation.LocationCode) : null,
                    partnerPatchCommand.InsuranceReference,
                    partnerPatchCommand.MonthFee,
                    partnerPatchCommand.TermInMonths);
            }
            else if (orderCountryPatchCommand is OrderCountryPatchCommand countryPatchCommand)
            {
                data = new OrderPatchCountryActionData(
                    countryPatchCommand.Id,
                    countryPatchCommand.OrderStatus,
                    countryPatchCommand.OrderServiceBusInfo.PartnerOrderItemId,
                    countryPatchCommand.AmazonBillingAgreementId,
                    countryPatchCommand.CustomerInformation != null ? new CustomerSQL(
                    countryPatchCommand.CustomerInformation.AddressLine1,
                    countryPatchCommand.CustomerInformation.AddressLine2,
                    countryPatchCommand.CustomerInformation.AddressLine3,
                    countryPatchCommand.CustomerInformation.AddressLine4,
                    countryPatchCommand.CustomerInformation.BuyerName,
                    countryPatchCommand.CustomerInformation.ParsedBuyername?.GivenName,
                    countryPatchCommand.CustomerInformation.ParsedBuyername?.MiddleName,
                    countryPatchCommand.CustomerInformation.ParsedBuyername?.Surname1,
                    countryPatchCommand.CustomerInformation.ParsedBuyername?.Surname2,
                    countryPatchCommand.CustomerInformation.Name,
                    countryPatchCommand.CustomerInformation.ParsedName?.GivenName,
                    countryPatchCommand.CustomerInformation.ParsedName?.MiddleName,
                    countryPatchCommand.CustomerInformation.ParsedName?.Surname1,
                    countryPatchCommand.CustomerInformation.ParsedName?.Surname2,
                    countryPatchCommand.CustomerInformation.Phone,
                    countryPatchCommand.CustomerInformation.City,
                    countryPatchCommand.CustomerInformation.CountryCode,
                    countryPatchCommand.CustomerInformation.District,
                    countryPatchCommand.CustomerInformation.County,
                    countryPatchCommand.CustomerInformation.PostalCode,
                    countryPatchCommand.CustomerInformation.StateOrRegion,
                    countryPatchCommand.CustomerInformation.AddressType,
                    countryPatchCommand.CustomerInformation.Email,
                    countryPatchCommand.CustomerInformation.IdCard,
                    countryPatchCommand.CustomerInformation.Gender,
                    countryPatchCommand.CustomerInformation.BirthDate,
                    countryPatchCommand.CustomerInformation.Nationality,
                    countryPatchCommand.CustomerInformation.Province,
                    countryPatchCommand.CustomerInformation.Occupation,
                    countryPatchCommand.CustomerInformation.StreetName,
                    countryPatchCommand.CustomerInformation.StreetType) : null,
                    countryPatchCommand.AmountToRefund,
                    countryPatchCommand.VehicleReadinessDate,
                    countryPatchCommand.IBAN,
                    countryPatchCommand.DeliveryInformation.DeliveryDate,
                    countryPatchCommand.EstimatedDeliveryDate,
                    countryPatchCommand.KMRunatReturnRequestDay,
                    countryPatchCommand.DeliveryInformation.KMatDelivery,
                    countryPatchCommand.NumberPlate,
                    countryPatchCommand.DamageConditions,
                    countryPatchCommand.ReturnOutcome,
                    countryPatchCommand.ReturnOutcomeDay,
                    countryPatchCommand.ContractId,
                    countryPatchCommand.ContractAgreedEndDate,
                    countryPatchCommand.ContractEarlyTerminationDate,
                    countryPatchCommand.ContractStatus,
                    countryPatchCommand.ReturnReason,
                    countryPatchCommand.CancelationReason,
                    countryPatchCommand.LocalContractPlatformURL);


            }

            return data;
        }
        /// <summary>
        /// Generate Cancel order email
        /// </summary>
        /// <param name="orderSQL"></param>        
        /// <returns></returns>
        protected internal virtual async Task<(EmailSQLData, OrderEmailData)> GenerateCancelOrderEmail(OrderPatchCommandBase orderSQL)
        {
            OrderEmailData orderEmail;
            EmailSQLData email;
            try
            {
                orderEmail = _orderRepository.GetOrderEmailById(orderSQL.Id.ToString(), EmailTypeEnum.CancelOrder);
            }
            catch (EmailTemplateConflictException ex)
            {
                _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Warning, errorDescription: $"{ex.Message}. Configure it", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return (null, null);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Error, errorDescription: $"Generating email to cancel the order {orderSQL.OmegaId}. CountryDelegationEmail of country delegation {orderSQL.CountryDelegationId} is null", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return (null, null);
            }
            if (orderEmail == null)
            {
                _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Warning, errorDescription: $"Generating email to cancel the order {orderSQL.OmegaId}. CountryDelegationEmail of country delegation {orderSQL.CountryDelegationId} is null");
                return (null, null);
            }
            try
            {
                email = await _emailFactory.GenerateCancelEmail(orderEmail);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Error, errorDescription: $"Error generating email to cancel the order {orderSQL.OmegaId}. Error CountryDelegationEmail of country delegation {orderSQL.CountryDelegationId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return (null, orderEmail);
            }
            return (email, orderEmail);
        }
        protected internal virtual async Task<(EmailSQLData, OrderEmailData)> GenerateDeniedCRAEmail(OrderCountryPatchCommand orderSQL)
        { 
            return await GenerateCancelOrderEmail(orderSQL);
        }

        /// <summary>
        /// Once I get the current values from the Order in the database
        /// And after patching it with the new values
        /// The order has to have coherence (no cancellation reason in no cancelled status, validated info in the following statuses...)
        /// </summary>
        /// <param name="currentOrderStatus"></param>
        /// <param name="patchOrder"></param>
        /// <param name="withPartner"></param>
        /// <param name="errors"></param>
        /// <returns></returns>
        public bool ValidatePatchInformation(string currentOrderStatus, OrderModelPatchBaseDto patchOrder, bool withPartner, out Dictionary<string, string> errors)
        {
            if (patchOrder is null)
            {
                throw new ArgumentNullException(nameof(patchOrder));
            }

            errors = new Dictionary<string, string>();
            OrderStatusEnum currentOrderStatusEnum;
            OrderStatusEnum newOrderStatusEnum;

            try
            {
                currentOrderStatusEnum = OrderStatusEnum.New(currentOrderStatus);
                newOrderStatusEnum = OrderStatusEnum.New(patchOrder.OrderStatus);
            }
            catch (NotImplementedException)
            {
                errors.Add(nameof(patchOrder.OrderStatus), $"The status {currentOrderStatus} is wrong");
                return false;
            }
            //Validate if contract status is ok
            if (!string.IsNullOrWhiteSpace(patchOrder.ContractStatus))
            {
                ContractStatus contractStatus = null;
                try
                {
                    contractStatus = ContractStatus.New(patchOrder.ContractStatus);
                }
                catch (NotImplementedException)
                {
                    var field = nameof(patchOrder.ContractStatus);
                    var error = "Incorrect contract status. Please review the list of valid values ( valid, returned, early-terminated, expired, cancelled, finalized, renewed)";
                    errors.Add(field, error);
                    return false;
                }
            }
            //Only when the contract was signed, customer could say when it will terminate
            if (patchOrder.ContractAgreedEndDate.HasValue)
            {
                if (!currentOrderStatusEnum.IsSigned && !newOrderStatusEnum.IsSigned)
                {
                    var field = nameof(patchOrder.ContractAgreedEndDate);
                    var error = "The contract agreed end date can be included when the contract is signed";
                    errors.Add(field, error);
                    return false;
                }
            }
            //Only whe the contract was signed, customer could say when it will terminate
            if (!string.IsNullOrWhiteSpace(patchOrder.CancelationReason))
            {
                if (!currentOrderStatusEnum.IsCanceled && !newOrderStatusEnum.IsCanceled)
                {
                    var field = nameof(patchOrder.CancelationReason);
                    var error = $"The cancelation reason only can be included when the order is cancelled";
                    errors.Add(field, error);
                    return false;
                }
            }
            //Only whe the contract was signed, customer could say when it will terminate
            if (!string.IsNullOrWhiteSpace(patchOrder.ReturnReason))
            {
                if ((currentOrderStatusEnum != OrderStatusEnum.ReturnRequested && currentOrderStatusEnum != OrderStatusEnum.ReturnRequestInformed && currentOrderStatusEnum != OrderStatusEnum.ReturnedCarCollected && currentOrderStatusEnum != OrderStatusEnum.Refunded) &&
                    (newOrderStatusEnum != OrderStatusEnum.ReturnRequested && currentOrderStatusEnum != OrderStatusEnum.ReturnRequestInformed && newOrderStatusEnum != OrderStatusEnum.ReturnedCarCollected && currentOrderStatusEnum != OrderStatusEnum.Refunded))
                {
                    var field = nameof(patchOrder.ReturnReason);
                    var error = $"The return reason only can be included when the order is returned";
                    errors.Add(field, error);
                    return false;
                }
            }

            if (newOrderStatusEnum == OrderStatusEnum.ReturnRequested)
            {
                if (string.IsNullOrWhiteSpace(patchOrder.ReturnReason))
                {
                    var field = nameof(patchOrder.ReturnReason);
                    var error = $"ReturnReason must have a value when order status changes to {OrderStatusEnum.ReturnRequested.ToString()}";
                    errors.Add(field, error);
                    return false;
                }
            }
            //Check if the returnOutcome, kmRunatReturnRequestDay, damageConditions has value when order status change to ReturnRequestInformed
            if (newOrderStatusEnum == OrderStatusEnum.ReturnRequestInformed)
            {

                if (string.IsNullOrWhiteSpace(patchOrder.KMRunatReturnRequestDay))
                {
                    var field = nameof(patchOrder.KMRunatReturnRequestDay);
                    var error = $"KMRunatReturnRequestDay must have a value when order status changes to {OrderStatusEnum.ReturnRequestInformed}";
                    errors.Add(field, error);
                    return false;
                }
                if (string.IsNullOrWhiteSpace(patchOrder.ReturnOutcome))
                {
                    var field = nameof(patchOrder.ReturnOutcome);
                    var error = $"ReturnOutcome must have a value when order status changes to {OrderStatusEnum.ReturnRequestInformed}";
                    errors.Add(field, error);
                    return false;
                }
                else
                {
                    patchOrder.ReturnOutcomeDay = DateTime.Now.ToUniversalTime();
                }
                if (string.IsNullOrWhiteSpace(patchOrder.DamageConditions))
                {
                    var field = nameof(patchOrder.DamageConditions);
                    var error = $"DamageConditions must have a value when order status changes to {OrderStatusEnum.ReturnRequestInformed.ToString()}";
                    errors.Add(field, error);
                    return false;
                }
            }
            if ((newOrderStatusEnum == OrderStatusEnum.DeliveryDateConfirmed ||
                newOrderStatusEnum == OrderStatusEnum.Delivered)
                && withPartner)
            {

                // Check if EstimatedDeliveryDate has value when Order Status changes to DeliveryDateConfirmed
                if (!patchOrder.EstimatedDeliveryDate.HasValue)
                {
                    var field = nameof(patchOrder.EstimatedDeliveryDate);
                    var error = $"EstimatedDeliveryDate must have a value when order status changes to {OrderStatusEnum.DeliveryDateConfirmed}";
                    errors.Add(field, error);
                    return false;
                }
                // Check if NumberPlate has value when Order Status changes to Delivered
                if (string.IsNullOrWhiteSpace(patchOrder.NumberPlate))
                {
                    var field = nameof(patchOrder.NumberPlate);
                    var error = $"NumberPlate must have a value when order status changes to {OrderStatusEnum.Delivered}";
                    errors.Add(field, error);
                    return false;
                }
                // Check if ContractId has value when Order Status changes to Delivered
                if (string.IsNullOrWhiteSpace(patchOrder.ContractId))
                {
                    var field = nameof(patchOrder.ContractId);
                    var error = $"ContractId must have a value when order status changes to {OrderStatusEnum.Delivered}";
                    errors.Add(field, error);
                    return false;
                }
                // Check if ContractId has value when Order Status changes to Delivered
                if (string.IsNullOrWhiteSpace(patchOrder.IBAN))
                {
                    var field = nameof(patchOrder.IBAN);
                    var error = $"IBAN must have a value when order status changes to {OrderStatusEnum.Delivered}";
                    errors.Add(field, error);
                    return false;
                }
                // Check if VehicleReadinessDate has value when Order Status changes to Delivered
                if (!patchOrder.VehicleReadinessDate.HasValue)
                {
                    var field = nameof(patchOrder.VehicleReadinessDate);
                    var error = $"VehicleReadinessDate must have a value when order status changes to {OrderStatusEnum.Delivered}";
                    errors.Add(field, error);
                    return false;
                }
            }
            if (newOrderStatusEnum == OrderStatusEnum.Delivered)
            {
                // Check if KMatDelivery has value when Order Status changes to Delivered
                if (string.IsNullOrWhiteSpace(patchOrder.KMatDelivery))
                {
                    var field = nameof(patchOrder.KMatDelivery);
                    var error = $"KMatDelivery field must have a value when order status changes to {OrderStatusEnum.Delivered.ToString()}";
                    errors.Add(field, error);
                    return false;
                }
                // Check if DeliveryDate has value when Order Status changes to Delivered, if not, uses today's date
                if (!patchOrder.DeliveryDate.HasValue)
                {
                    patchOrder.DeliveryDate = DateTime.Now.ToUniversalTime();
                }
            }
                     

            var approved = ReturnOutcomeEnum.Approved.ToString().ToLower();
            var declined = ReturnOutcomeEnum.Declined.ToString().ToLower();
            if (newOrderStatusEnum == OrderStatusEnum.ReturnedCarCollected && patchOrder.ReturnOutcome != approved)
            {
                var field = nameof(patchOrder.OrderStatus);
                var error = $"ReturnOutcome must be '{approved}' when order status changes to {OrderStatusEnum.ReturnedCarCollected}";
                errors.Add(field, error);
                return false;
            }

            if (newOrderStatusEnum == OrderStatusEnum.ReturnRequested && currentOrderStatus == OrderStatusEnum.ReturnRequestInformed.ToString() && patchOrder.ReturnOutcome != declined)
            {
                var field = nameof(patchOrder.OrderStatus);
                var error = $"ReturnOutcome must be '{declined}' when order status changes to {OrderStatusEnum.ReturnedCarCollected} from {OrderStatusEnum.ReturnRequestInformed}";
                errors.Add(field, error);
                return false;
            }

            return true;
        }

		/// <summary>
		/// Validate Patch correct Status Flow
		/// </summary>
		/// <param name="currentOrderStatus"></param>
		/// <param name="newOrderStatus"></param>
		/// <param name="error"></param>
		/// <param name="IsLDA"></param>
		/// <returns></returns>
		public bool ValidatePatch(string currentOrderStatus, string newOrderStatus, out string error, bool IsLDA = false)
        {
            OrderStatusEnum currentOrderStatusEnum = null;
            OrderStatusEnum newOrderStatusEnum = null;

            try
            {
                currentOrderStatusEnum = OrderStatusEnum.New(currentOrderStatus);
            }
            catch (NotImplementedException)
            {
                error = $"The status {currentOrderStatus} is wrong";
                return false;
            }
            try
            {
                newOrderStatusEnum = OrderStatusEnum.New(newOrderStatus);
            }
            catch (NotImplementedException)
            {
                error = $"The status {newOrderStatus} is wrong. Please review it's one of the allowed statuses";
                return false;
            }

            OrderStatusEnum.ValidateFlowEnum result;

            if (IsLDA)
            {
                result = OrderStatusEnum.ValidateLDAStatusFlow(newOrderStatusEnum, currentOrderStatusEnum);
            }
            else
            {
                result = OrderStatusEnum.ValidateStatusFlow(newOrderStatusEnum, currentOrderStatusEnum);
            }

            switch (result)
            {
                case OrderStatusEnum.ValidateFlowEnum.IncorrectFlow:
                    error = "Incorrect flow: The requested order status change is not allowed";
                    break;
                case OrderStatusEnum.ValidateFlowEnum.InternalState:
                    error = "Incorrect flow: The requested order status change is not allowed";
                    break;
                case OrderStatusEnum.ValidateFlowEnum.NotAllowedToBeCanceled:
                    error = "Incorrect flow: It's not allowed to cancel the order in the current status";
                    break;
                default:
                    error = string.Empty;
                    break;
            }
            return result == OrderStatusEnum.ValidateFlowEnum.Ok;
        }

        /// <summary>
        /// Send SB message after 
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <param name="modifiedFields"></param>
        protected internal virtual async Task SendSBMessageAsync(OrderPatchCommandBase orderSQL, List<string> modifiedFields)
        {
            OrderMessage busOrder = null;
            List<ProcessBusBase> busOrders = new List<ProcessBusBase>();
            OrderActions orderActions = OrderActions.OrderUpdated;
            if (modifiedFields.Contains("/orderStatus"))
            {
                orderActions = OrderActions.OrderStatusUpdated;
            }
            busOrder = FillOrderMessageByOrderSql(orderActions, orderSQL, modifiedFields);
            busOrders.Add(new ProcessBusBase()
            {
                BusEntity = busOrder,
                Locale = orderSQL.OrderServiceBusInfo.OwnerSubscriptionFilter
			});

            await SendOrderResultsToBus(busOrders, orderSQL.OrderServiceBusInfo.CountryCode, orderSQL.Id, orderSQL.CountryDelegationId);
        }
        /// <summary>
        /// Sent result to bus
        /// </summary>
        /// <param name="busOrders"></param>
        /// <param name="owner"></param>
        /// <param name="id"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        protected internal virtual async Task SendOrderResultsToBus(List<ProcessBusBase> busOrders, string owner, int id, int countryDelegationId)
        {
            foreach (var busc in busOrders)
            {
                //Send campaign to service bus
                OrderMessage busOrder = busc.BusEntity as OrderMessage;
                Response response = null;
                bool busResult = false;
                try
                {
                    if (_serviceSettings.Value.SendServiceBusMessage)
                    {
                        response = await serviceBusGeneric.SendGenericMessageAsync(busc.Locale, busOrder);
                    }
                    else
                    {
                        response = new Response() { result = true, message = busc.Locale, messageBody = JsonConvert.SerializeObject(busOrder), messageId = busc.Locale+"_"+Guid.NewGuid().ToString() };
                    }
                    busResult = response.result;
                }
                catch
                {
                    busResult = false;
                }
                if (!busResult)
                {
                    _plasmaLogger.WriteLog(null, null, errorDescription: $"{owner} - Error sending change order status to bus service with order id: {id}");
                }
                try
                {
                    var serviceBusMessageData = new ServiceBusMessageData(countryDelegationId,
                        EntityTypeEnum.Order,
                        busOrder.OrderId,
                        response.messageId,
                        response.messageBody,
                        DateTime.Now.ToUniversalTime());
                    
                    await _serviceBusMessageRepository.AddNewServiceBusMessageDataAsync(serviceBusMessageData);
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(id.ToString(), LogCodes.Error, string.Empty, $"Order sent to service bus. ChangeOrderStatus. Locale {busc.Locale} Mk orderId {busOrder?.MarketplaceOrderId}", CustomJsonConvert.SerializeObject(ex));
                }
            }
        }

        /// <summary>
        /// Accept Credit risk
        /// If the previous status was denied
        /// If the previous status is other process with the general flow
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <param name="olderStatus"></param>
        /// <param name="partnerAction"></param>
        /// <param name="partnerOrder"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult AcceptCRA(OrderCountryPatchCommand orderSQL, string olderStatus, bool partnerAction, bool partnerOrder)
        {
            var status = OrderStatusEnum.New(olderStatus);
            if (status == OrderStatusEnum.DeniedCRA)
            {
                return AcceptCreditFromDenied(orderSQL);
            }
            else
            {
                return ChangeOrderStatus(orderSQL, olderStatus, partnerAction : partnerAction, partnerOrder: partnerOrder, null);
            }
        }
        /// <summary>
        /// New request to change order status
        /// In the repository we test if the country delegation allow it
        /// We have to increase the stock        
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult AcceptCreditFromDenied(OrderCountryPatchCommand orderCountryPatchCommand)
        {
            string stockWarning = string.Empty;
            var status = OrderStatusEnum.New(orderCountryPatchCommand.OrderStatus);
            RequestTypeEnum requestType = RequestTypeEnum.ChangeOrderStatus;
            try
            {
                var changeOrderInfo = new OrderChangeInfo(false, requestType, null);
                _orderRepository.ManageChangeOrderStatus(new Ald.Omega.Dispatcher.Domain.DataEntities.OrderPatchBase(orderCountryPatchCommand.Id), out stockWarning, changeOrderInfo, "AcceptCreditFromDenied", $"Accepted after denied from country. New status {status}", OrderStatusEnum.AcceptedCRA);

                if (changeOrderInfo.WarningRequest)
                {
                    _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
                }
            }
            catch (Exception ex) when (ex is InitialStockException ||
                               ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderCountryPatchCommand.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (InvalidOperationException ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.OrderStatusUpdate, string.Empty, $"Accepted after denied from country - Order: {orderCountryPatchCommand.OmegaId}.", CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.Conflict, ex.Message);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Error, string.Empty, $"Accepted after denied from country - Order: {orderCountryPatchCommand.OmegaId}.", CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.InternalError, "Internal error. Error accepting credit risk from denied");
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Warning, errorDescription: $"Update stock error {stockWarning} ");
            }
            return new ProcessResult(ResultCodes.Ok, "Patch processed successfully");
        }

        /// <summary>
        /// Refund order
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult RefundOrder(OrderCountryPatchCommand orderSQL)
        {           
            var status = OrderStatusEnum.New(orderSQL.OrderStatus);
            try
            {
                _orderRepository.RefundOrder(new Ald.Omega.Dispatcher.Domain.DataEntities.OrderRefundData(orderSQL.Id, orderSQL.AmountToRefund), "RefundOrder", $"Order refunded. New status {status}");
            }
            catch (InvalidOperationException ex)
            {
                _plasmaLogger.WriteLog(orderSQL.OmegaId, LogCodes.Warning, string.Empty, $"Error updating order status to '{status}' - Order: {orderSQL.OmegaId}.", CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.BadRequest, $"{ex.Message}'.");
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderSQL.OmegaId, LogCodes.Error, string.Empty, $"Error updating order status to '{status}' - Order: {orderSQL.OmegaId}.", CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.InternalError, $"Internal error updating order status to '{status}'.");
            }
            return new ProcessResult(ResultCodes.Ok, "Patch processed successfully");
        }

        /// <summary>
        /// Process of reject an order by the country
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <param name="source"></param>
        /// <param name="note"></param>
        /// <param name="email"></param>
        /// <param name="partnerAction">If its a partner action, we need to pass to the repository the info. to create only the update stock op. when the order is cancelled</param>
        /// <param name="orderEmail"> it is needed to add CountryDelegationEmail to order email in repository</param>
        /// <returns></returns>
        protected internal virtual ProcessResult RejectOrder(OrderRejectCommand orderSQL, string source = "Country", string note = "Order canceled by the country", EmailSQLData email = null, bool partnerAction = false, OrderEmailData orderEmail = null)
        {
            string stockWarning = string.Empty;
            ResultCodes resultCode = ResultCodes.Ok;
            string description = "Patch processed successfully";
            string logDescription = string.Empty;
            RequestTypeEnum requestType = RequestTypeEnum.CancelOrder;
            try
            {
                var changeOrderInfo = new OrderChangeInfo(partnerAction, requestType, email);

                var rejectionData = new Ald.Omega.Dispatcher.Domain.DataEntities.OrderRejectionData(orderSQL.Id, OrderStatusEnum.New(orderSQL.OrderStatus), orderSQL.CancelationReason);
                _orderRepository.ManageChangeOrderStatus(rejectionData, out stockWarning, changeOrderInfo, source: source, notes: note, OrderStatusEnum.New(orderSQL.OrderStatus));

                if (changeOrderInfo.WarningRequest)
                {
                    _plasmaLogger.WriteLog(orderSQL.OmegaId, LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
                }
            }
            catch (Exception ex) when (ex is InitialStockException ||
                              ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderSQL.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (ArgumentNullException ex)
            {
                resultCode = ResultCodes.BadRequest;
                description = $"Error processing the status change request. {logDescription}";
                _plasmaLogger.WriteLog("1", LogCodes.Error, errorDescription: ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            catch (Exception ex)
            {
                logDescription = $"{ex.Message} - Order: {orderSQL.OmegaId}.";
                resultCode = ResultCodes.InternalError;
                description = $"Error processing the status change request. {logDescription}";
                _plasmaLogger.WriteLog("1", LogCodes.Error, errorDescription: description, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(orderSQL.OmegaId, LogCodes.Warning, errorDescription: $"Update stock error {stockWarning} ");
            }
            return new ProcessResult(resultCode, description);
        }
        /// <summary>
        /// Process of delivery an order by the country
        /// </summary>
        /// <param name="order"></param>
        /// <returns></returns>
        protected internal virtual ProcessResult DeliverPartnerOrder(OrderCountryPatchCommand order)
        {
            string stockWarning = string.Empty;
            ResultCodes resultCode = ResultCodes.Ok;
            string description = "Patch processed successfully";
            string logDescription = string.Empty;
            try
            {
                var changeOrderInfo = new OrderChangeInfo(partnerAction: false, RequestTypeEnum.ChangeOrderStatus);
                var result = _orderRepository.ManageChangeOrderStatus(new Ald.Omega.Dispatcher.Domain.DataEntities.OrderPatchDeliveryData(order.Id, order.DeliveryInformation.KMatDelivery, order.DeliveryInformation.DeliveryDate), out stockWarning, changeOrderInfo, source: "Country", notes: $"Status changed to {OrderStatusEnum.ConfirmedToCustomer} by the country", OrderStatusEnum.Delivered);
                if (changeOrderInfo.WarningRequest)
                {
                    _plasmaLogger.WriteLog(order.OmegaId, LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
                }
                if (!result)
                {
                    logDescription = $"The new status of the order is not valid due to its current status - Order: {order.OmegaId}.";
                    resultCode = ResultCodes.BadRequest;
                    description = "The new status of the order is not valid due to its current status.";
                }
            }
            catch (Exception ex) when (ex is InitialStockException ||
                              ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(order.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {order.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (ArgumentException ex)
            {
                resultCode = ResultCodes.BadRequest;
                description = $"Error processing the status change request. {logDescription}";
                _plasmaLogger.WriteLog("1", LogCodes.Error, errorDescription: ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            catch (Exception ex)
            {
                logDescription = $"{ex.Message} - Order: {order.OmegaId}.";
                resultCode = ResultCodes.InternalError;
                description = "Error processing the status change request.";
            }
            if (!string.IsNullOrWhiteSpace(logDescription))
            {
                _plasmaLogger.WriteLog("1", LogCodes.Error, string.Empty, logDescription);
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(order.OmegaId, LogCodes.Warning, errorDescription: $"Update stock error {stockWarning} ");
            }
            return new ProcessResult(resultCode, description);
        }

        /// <summary>
        /// Process of dispatch (confirmed-to-customer) an order by the country
        /// </summary>
        /// <param name="orderCommand"></param>
        /// <param name="orderStatus"></param>
        /// <param name="partnerOrder"></param>
        /// <param name="partnerAction"></param>        
        /// <returns></returns>
        protected internal virtual ProcessResult DispatchOrder(OrderPatchCommandBase orderCommand, OrderStatusEnum orderStatus, bool partnerOrder, bool partnerAction)
        {
            string stockWarning = string.Empty;
            ResultCodes resultCode = ResultCodes.Ok;
            string description = "Patch processed successfully";
            string logDescription = string.Empty;
            try
            {
                //Generate request if it's a partner order or if not, the status is confirmed-to-customer, in Amz generates the payment
                bool generateRequest = false;
                if(partnerOrder)
                {
                    generateRequest = true;
                }
                else
                {
                    generateRequest = orderStatus == OrderStatusEnum.ConfirmedToCustomer && !partnerAction;
                }
                //Request to change the status if the status is confirmed to customer it's a marketplaceorder and not a partner action
                RequestTypeEnum request = generateRequest ? RequestTypeEnum.ChangeOrderStatus : null;
                var changeOrderInfo = new OrderChangeInfo(partnerAction: partnerAction, request);
                bool result = false;
                if (orderCommand is OrderCountryPatchCommand orderCommandCountry)
                {
                    result = _orderRepository.ManageChangeOrderStatus(new OrderPatchDispatchedActionData(orderCommand.Id, orderCommand.OrderStatus, "", orderCommandCountry.ContractId, orderCommandCountry.NumberPlate, orderCommandCountry.IBAN, orderCommandCountry.VehicleReadinessDate, orderCommandCountry.EstimatedDeliveryDate), out stockWarning, changeOrderInfo, source: "Country", notes: $"Status changed to {OrderStatusEnum.ConfirmedToCustomer} by the country", OrderStatusEnum.New(orderCommand.OrderStatus));
                }
                else
                {
                    result = _orderRepository.ManageChangeOrderStatus(new OrderPatchDispatchedActionData(orderCommand.Id, orderCommand.OrderStatus, "", null, null, null, null, null), out stockWarning, changeOrderInfo, source: "Country", notes: $"Status changed to {OrderStatusEnum.ConfirmedToCustomer} by the country", OrderStatusEnum.New(orderCommand.OrderStatus));
                }

                if (changeOrderInfo.WarningRequest)
                {
                    _plasmaLogger.WriteLog(orderCommand.OmegaId, LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
                }
                if (!result)
                {
                    logDescription = $"The new status of the order is not valid due to its current status - Order: {orderCommand.OmegaId}.";
                    resultCode = ResultCodes.BadRequest;
                    description = "The new status of the order is not valid due to its current status.";
                }
            }
            catch (Exception ex) when (ex is InitialStockException ||
                             ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderCommand.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (ArgumentException ex)
            {
                resultCode = ResultCodes.BadRequest;
                description = $"Error processing the status change request. {logDescription}";
                _plasmaLogger.WriteLog("1", LogCodes.Error, errorDescription: ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            catch (Exception ex)
            {
                logDescription = $"{ex.Message} - Order: {orderCommand.OmegaId}.";
                resultCode = ResultCodes.InternalError;
                description = "Error processing the status change request.";
            }
            if (!string.IsNullOrWhiteSpace(logDescription))
            {
                _plasmaLogger.WriteLog("1", LogCodes.Error, string.Empty, logDescription);
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(orderCommand.OmegaId, LogCodes.Warning, errorDescription: $"Update stock error {stockWarning} ");
            }
            return new ProcessResult(resultCode, description);
        }


        /// <summary>
        /// Process of validation of an order by the country
        /// We will save the countryContractUrl
        /// If the order is not from a Partner, we will send an email to the customer
        /// </summary>
        /// <param name="orderCountryPatchCommand"></param>        
        /// <returns></returns>
        protected internal virtual async Task<ProcessResult> ValidateOrderAsync(OrderCountryPatchCommand orderCountryPatchCommand)
        {
            string stockWarning;
            if (string.IsNullOrWhiteSpace(orderCountryPatchCommand.LocalContractPlatformURL))
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Validation Order: {orderCountryPatchCommand.OmegaId}. without LocalContractPlatformURL");
                return new ProcessResult(ResultCodes.BadRequest, "The LocalContractPlatformURL is required in the validation order process");
            }
            if (string.IsNullOrWhiteSpace(orderCountryPatchCommand.MarketplaceId))
            {

                _plasmaLogger.WriteLog(((orderCountryPatchCommand?.Id) ?? 0).ToString(), LogCodes.Warning, errorDescription: $"marketplace null for the order {orderCountryPatchCommand?.Id}");
                return new ProcessResult(ResultCodes.InternalError, $"The order mail generation fails. Order: Error getting the order marketplace for the order {orderCountryPatchCommand?.Id}");
            }
            EmailSQLData email;
            string guidIdentification = Guid.NewGuid().ToString();
            email = FillEmailValidateOrder(orderCountryPatchCommand, orderCountryPatchCommand.MarketplaceId, guidIdentification, out OrderEmailData orderEmailData, out string error);
            if (!string.IsNullOrWhiteSpace(error))
            {
                return new ProcessResult(ResultCodes.InternalError, error);
            }
            try
            {
                var changeOrderInfo = new OrderChangeInfo(partnerAction: false, RequestTypeEnum.ChangeOrderStatus, email);
                var validationData = new Ald.Omega.Dispatcher.Domain.DataEntities.OrderValidationData(orderCountryPatchCommand.Id, orderCountryPatchCommand.LocalContractPlatformURL, guidIdentification, orderCountryPatchCommand.EstimatedDeliveryDate);

                var result = _orderRepository.ManageChangeOrderStatus(validationData, out stockWarning, changeOrderInfo, source: "ValidateOrder", notes: $"Status changed to {OrderStatusEnum.Validated} by the country", OrderStatusEnum.Validated);
                if (changeOrderInfo.WarningRequest)
                {
                    _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Warning, errorDescription: "Order sold or cancelled can't update stock");
                }
            }
            catch (Exception ex) when (ex is InitialStockException ||
                             ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {orderCountryPatchCommand.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Error, string.Empty, $"The order is already validated - Order: {orderCountryPatchCommand.OmegaId} OrderId {orderCountryPatchCommand.Id}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                return new ProcessResult(ResultCodes.InternalError, "The order is already validated.");
            }
            //Send sms
            try
            {
                var sendMsgResult = await _smsService.SendMessageAsync(orderCountryPatchCommand, orderEmailData?.OwnerCountryCode, orderEmailData?.MarketplaceType, orderEmailData?.GuidIdentification, string.Empty);
                var result = sendMsgResult.Item1;
                var body = sendMsgResult.Item2;
                if (!result)
                {
                    _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Error, string.Empty, $"Error sending sms - Order: {orderCountryPatchCommand.OmegaId} - marketplaceType:{orderEmailData.MarketplaceType}.");
                }
                else
                {
                    _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.OrderValidatedbyCountry, string.Empty, errorDescription: $"Sms sent with body {body} for the - Order: {orderCountryPatchCommand.OmegaId}.");
                }
            }
            catch (CommunicationException ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Error, string.Empty, $"Error connecting to send sms - Order: {orderCountryPatchCommand.OmegaId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            catch (ArgumentException ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Error, string.Empty, $"Error parameters empty - Order: {orderCountryPatchCommand.OmegaId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.Id.ToString(), LogCodes.Error, string.Empty, $"Error sending sms - Order: {orderCountryPatchCommand.OmegaId}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                _plasmaLogger.WriteLog(orderCountryPatchCommand.OmegaId, LogCodes.Warning, errorDescription: $"Update stock error {stockWarning} ");
            }
            return new ProcessResult(ResultCodes.Ok, "Patch processed successfully");
        }
        /// <summary>
        /// If the marketplace is not ALDFLEX try to build the email
        /// </summary>
        /// <param name="orderSQL"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="orderEmail"></param>
        /// <param name="error"></param>
        /// <returns></returns>
        /// <summary>
        /// If the marketplace is not ALDFLEX try to build the email
        /// </summary>
        /// <param name="orderCommand"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="guidIdentification"></param>
        /// <param name="orderEmail"></param>
        /// <param name="error"></param>
        /// <returns></returns>
        private EmailSQLData FillEmailValidateOrder(OrderCountryPatchCommand orderCommand, string marketplaceId, string guidIdentification, out OrderEmailData orderEmail, out string error)
        {
            error = null;
            EmailSQLData email = null;
            orderEmail = null;
            if (marketplaceId != MarketplaceEnum.ALDFlex.MarketplaceId)
            {
                try
                {
                    orderEmail = _orderRepository.GetOrderEmailById(orderCommand.Id.ToString(), EmailTypeEnum.ConfirmOrder);
                }
                catch (EmailTemplateConflictException ex)
                {
                    _plasmaLogger.WriteLog(orderCommand.Id.ToString(), LogCodes.Error, errorDescription: $"{ex.Message}. Configure it", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    error = $"The order mail generation failed getting the template info";
                    return null;
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(orderCommand.Id.ToString(), LogCodes.Error, string.Empty, $"The order mail generation fails - Order: {orderCommand.OmegaId} OrderId {orderCommand.Id}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    error = $"The order mail generation failed getting the template info - Generic error";
                    return null;
                }
                if (orderEmail == null)
                {
                    _plasmaLogger.WriteLog(orderCommand.Id.ToString(), LogCodes.Error, errorDescription: $"Generating email to validate the order {orderCommand.OmegaId}. CountryDelegationEmail of country delegation {orderCommand.CountryDelegationId} is null. Configure it");
                    error = $"Generating email to validate the order { orderCommand.OmegaId }.CountryDelegationEmail of country delegation { orderCommand.CountryDelegationId} is null.Configure it";
                    return null;
                }
                orderEmail.GuidIdentification = guidIdentification;
                orderEmail.CountryURI = orderCommand.LocalContractPlatformURL;
                //Not send Validation in ALDFLEX
                try
                {
                    email = _emailFactory.GenerateOrderValidationEmail(orderEmail).GetAwaiter().GetResult();
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(orderCommand.Id.ToString(), LogCodes.Error, string.Empty, $"The order mail generation fails - Order: {orderCommand.OmegaId} OrderId {orderCommand.Id}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    error = $"The order mail generation failed";
                    return null;
                }
            }
            return email;
        }
    }
}


Me piden cubrir los siguientes métodos:

HandleModifiedFields
PendingSignature
ChangeOrderStatusMarketplace (ManageExceptions)
ChangeOrderStatusPartner
FillOrderPatchDataBase with OrderPartnerPatchCommand type
SendOrderResultsToBus
DeliverPartnerOrder

Y estos son los test que hay ahora:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;

using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using FluentAssertions;
using Infrastructure;
using MarketplaceCommunicator.Factories;
using MarketplaceCommunicator.Interfaces;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Models.Order;
using Omega.Business.Models.Order.Patch;
using Plasma2API.Services.Tests.Factories;
using Plasma2API.Stock;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using Infraestructure.Enums;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.Results;
using Ald.Omega.Dispatcher.Application.Orders;
using Ald.Omega.Dispatcher.ServiceBus.Interfaces;
using Ald.Omega.Dispatcher.Domain.DataEntities;
using Ald.Omega.Dispatcher.Application;
using Ald.Omega.Dispatcher.Application.OrderActivation;
using FluentValidation;
using FluentValidation.Results;
using Omega.Business.Enums;
using RepositorySQLServer.Queries;
using System.Net.Http;

namespace Plasma2API.Services.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class OrderServicePatchActions_L0
    {
        private readonly Mock<IOrderRepository> _orderRepository;

        private readonly Mock<ILwAProfileRepository> _amzPayLoginRepository;

        private readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;

        private readonly Mock<IOrderRefundRepository> _orderRefundRepository;

        /// <summary>
        /// Country Delegation Repository
        /// </summary>
        protected Mock<ICountryDelegationRepository> _countryDelegationRepository;

        private readonly Mock<IConfiguration> _configuration;

        private Mock<IEmailFactory> _emailFactory;
        private readonly Mock<ISmsService> _smsService;
        private readonly Mock<IEmailRepository> _emailRepository;

        /// <summary>
        /// Service Settings
        /// </summary>
        protected readonly IOptions<Infrastructure.ServiceSettings> _serviceSettings;

        /// <summary>
        /// Customer Service Info Service
        /// </summary>
        protected readonly Mock<ICustomerServiceInfoServices> _customerServiceInfoServices;

        /// <summary>
        /// Transactions repository for transactions report.
        /// </summary>
        private readonly Mock<ITransactionRepository> _transactionRepository;

        /// <summary>
        /// Owner repository
        /// </summary>
        private readonly Mock<IOwnerRepository> _ownerRepository;

        /// <summary>
        /// Campaign repository
        /// </summary>
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;

        /// <summary>
        /// 
        /// </summary>
        protected Mock<IPlasmaLogger> _plasmaLogger;
        /// <summary>
        /// 
        /// </summary>
        protected readonly Mock<IStockManagement> _stockManagement;
        /// <summary>
        /// 
        /// </summary>
        protected readonly Mock<IMapper> _mapper;

        /// <summary>
        /// Service to send emails
        /// </summary>
        protected readonly Mock<IMailsService> _mailsService;
        private readonly Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> topicSender;

        private Mock<IModifiedFieldsClient> _modifiedFieldsClient;


        public OrderServicePatchActions_L0()
        {
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _stockManagement = new Mock<IStockManagement>();
            _mapper = new Mock<IMapper>();
            _orderRepository = new Mock<IOrderRepository>();
            _amzPayLoginRepository = new Mock<ILwAProfileRepository>();
            _serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>();
            _orderRefundRepository = new Mock<IOrderRefundRepository>();
            _mailsService = new Mock<IMailsService>();
            _emailRepository = new Mock<IEmailRepository>();
            _configuration = new Mock<IConfiguration>();
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            _emailFactory = new Mock<IEmailFactory>();
            _customerServiceInfoServices = new Mock<ICustomerServiceInfoServices>();
            _smsService = new Mock<ISmsService>();
            _transactionRepository = new Mock<ITransactionRepository>();
            _ownerRepository = new Mock<IOwnerRepository>();
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            topicSender = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>();
            _modifiedFieldsClient = new Mock<IModifiedFieldsClient>();

            string body = string.Empty;
            var tuple = (true, body);
            _smsService.Setup(p => p.SendMessageAsync(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), body)).ReturnsAsync(tuple);

            _emailRepository.Setup(p => p.Add(It.IsAny<EmailSQL>())).Returns(new EmailSQL());
            _orderRepository.Setup(p => p.GetOrderMarketplace(It.IsAny<int>())).Returns(MarketplaceEnum.CarMarket.MarketplaceId);
            string stockWarning = string.Empty;
            _orderRepository.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchDispatchedActionData>(), out stockWarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Returns(true);
            _orderRepository.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchDataBase>(), out stockWarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Returns(true);
            _orderRepository.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Returns(new OrderEmailData());

            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true);
            _emailFactory.Setup(x => x.GenerateReminderOrderEmail(It.IsAny<OrderEmailData>())).ReturnsAsync((new EmailSQLData("", "", "", "", "", 0, null, 0, null)));
            _emailFactory.Setup(x => x.GenerateCancelEmail(It.IsAny<OrderEmailData>())).ReturnsAsync((new EmailSQLData("", "", "", "", "", 0, null, 0, null)));
            _emailFactory.Setup(x => x.GenerateOrderValidationEmail(It.IsAny<OrderEmailData>())).ReturnsAsync((new EmailSQLData("", "", "", "", "", 0, null, 0, null)));
            _serviceSettings = Options.Create<Infrastructure.ServiceSettings>(SettingsFactory.GetServiceSettings());
        }
        [Fact]
        public async Task PatchOrder_WithCheckParameters_ShouldThrowArgumentException()
        {
            //Arrange
            var order = FillOrder();
            order.CustomerInformation = null;
            var service = CreateDefaultServices();

            //Arrange
            order = FillOrder();
            order.OrderStatus = "Fake";
            service = CreateDefaultServices();

            //Act
            var result = await service.Object.PatchOrderFromPartner("ES", order, new Dictionary<string, string>(), null);

            //Assert
            result.Result.Should().Be(ResultCodes.BadRequest, "fake order status");


            //Arrange
            order = FillOrder();
            service = CreateDefaultServices();

            //Act
            result = await service.Object.PatchOrderFromPartner("ES", order, new Dictionary<string, string>()
            {
                {nameof(OrderModel.OrderStatus) , "Fake Status"}
            }, null);

            //Assert
            result.Result.Should().Be(ResultCodes.BadRequest, "fake older status");
        }
        [Fact]
        public void PatchOrder_WithModifiedFields_ShouldSendSBMessage()
        {
            //Arrange
            var order = FillOrder();
            string textToLog = string.Empty;
            var service = CreateDefaultServices(mockHandleModifiedFields: false);
            service.Setup(p => p.HandleModifiedFields(It.IsAny<string>(),
                    It.IsAny<OrderPartnerPatchCommand>(),
                    It.IsAny<bool>(),
                    It.IsAny<string>(),
                   It.IsAny<Dictionary<string, string>>(),
                   It.IsAny<OrderReturnInfoSQL>(), out textToLog)
                   ).Returns(new List<string>()
                   {
                       "orderStatus"
                   });

            //Act
            var result = service.Object.PatchOrderFromPartner("ES", order, new Dictionary<string, string>(), null);

            //Assert
            service.Verify(p => p.SendSBMessageAsync(
                    It.IsAny<OrderPatchCommandBase>(),                    
                    It.IsAny<List<string>>()
                    ), Times.Once);
        }
        [Fact]
        public async Task PatchOrder_WithCheckingStatusAndOrderType_ShouldCallCorrectMethod()
        {
            var order = FillOrder(marketplaceId : "Mock");
            
            //Arrange  Same status

            var service = CreateDefaultServices();

            //Act
            order.OldOrderStatus = OrderStatusEnum.Validated.Code;
            var result = await service.Object.PatchOrder(order);
            //Assert
            result.Should().BeEquivalentTo(new ProcessResult(ResultCodes.Ok, string.Empty));


            //Arrange  - Order no partner type - new status different
            service = CreateDefaultServices();
            order = FillOrder(marketplaceId: "CMS");
            order.OrderStatus = OrderStatusEnum.CreditRiskInitiated.Code;

            //Act
            order.OldOrderStatus = OrderStatusEnum.CreditRiskInitiated.Code;
            order.IsPartnerOrder = false;
            result = await service.Object.PatchOrder(order);
            //Assert
            result.Should().BeEquivalentTo(new ProcessResult(ResultCodes.Ok, string.Empty));
            service.Verify(prop => prop.MarketplaceOrder(
                   It.IsAny<OrderStatusEnum>(),
                   It.IsAny<OrderPatchCommandBase>(),
                   It.IsAny<string>(),
                   It.IsAny<List<string>>()
                   ), Times.Once);


            //Arrange  - Order partner type - new status different
            service = CreateDefaultServices();           
            order = FillOrder(marketplaceId: "CMS");
            order.OldOrderStatus = OrderStatusEnum.CreditRiskInitiated.Code;
            order.IsPartnerOrder = true;
            //Act
            result = await service.Object.PatchOrder(order);
            //Assert
            result.Should().BeEquivalentTo(new ProcessResult(ResultCodes.Ok, string.Empty));
            service.Verify(prop => prop.ProcessPartnerOrder(It.IsAny<OrderStatusEnum>(),
                   It.IsAny<OrderPatchCommandBase>(),
                   It.IsAny<string>(),
                   It.IsAny<bool>(),
                   It.IsAny<List<string>>()), Times.Once);

        }


        [Fact]
        public void ChangeOrderStatus_WithCheckingOrderType_ShouldCallCorrectMethod()
        {
            //Partner type by default
            var order = FillOrderSQL(partnerType: true);
            //Arrange  Same status           
            var service = CreateDefaultServices(mockServiceCOS: false);
            service.Setup(p => p.ChangeOrderStatusMarketplace(
                It.IsAny<OrderPatchCommandBase>()
                )).Returns(new ProcessResult(ResultCodes.Ok, ""));

            service.Setup(p => p.ChangeOrderStatusPartner(
                It.IsAny<OrderPatchCommandBase>(),
                It.IsAny<string>(),
                It.IsAny<bool>()
                )).Returns(new ProcessResult(ResultCodes.Ok, ""));
            //Act
            var result = service.Object.ChangeOrderStatus(FillOrder(order), "",false,true, null);
            //Assert           
            service.Verify(prop => prop.ChangeOrderStatusPartner(
                It.IsAny<OrderPatchCommandBase>(),
                It.IsAny<string>(),
                It.IsAny<bool>()),
                Times.Once, "Same status uses this method");



            //Partner type by default
            order = FillOrderSQL(partnerType: false);
            //Arrange  Same status    
            //Act
            result = service.Object.ChangeOrderStatus(FillOrder(order), "",false,false,null);
            //Assert           
            service.Verify(prop => prop.ChangeOrderStatusMarketplace(
                It.IsAny<OrderPatchCommandBase>()
                ), Times.Once, "Same status uses this method");

        }


        [Fact]
        public void ChangeOrderStatusMarketplace_WithCheckingOrderType_ShouldCallCorrectMethod()
        {
            string stockWarning = string.Empty;
            //Partner type by default
            var order = FillOrderSQL(partnerType: false);
            //Arrange  Same status           
            var service = CreateDefaultServices();
            //Act
            var result = service.Object.ChangeOrderStatusMarketplace(FillOrder(order));
            //Assert
            _orderRepository.Verify(prop => prop.ManageChangeOrderStatus(It.IsAny<OrderPatchDataBase>(), out stockWarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>()), Times.Once);
            result.Should().BeEquivalentTo(new ProcessResult(ResultCodes.Ok, "Patch processed successfully"));
        }



        [Fact]
        public async Task MarketplaceOrder_WithDependingTheOrderStatus_ShouldCallCorrectMethod()
        {
            //Arrange
            var order = FillOrderSQL(partnerType: false);
            var service = CreateDefaultServices(mockServiceMO: false);
            var orderStatus = OrderStatusEnum.Validated;

            //Act
            var result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "",null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.ValidateOrderAsync(It.IsAny<OrderCountryPatchCommand>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.ConfirmedToCustomer;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "",null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.DispatchOrder(It.IsAny<OrderCountryPatchCommand>(),It.IsAny<OrderStatusEnum>(), It.IsAny<bool>(), It.IsAny<bool>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.DeniedCRA;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateDeniedCRAEmail(It.IsAny<OrderCountryPatchCommand>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.RejectedbyALD;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.RejectedbyMarketplace;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.RejectedbyCustomer;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.RejectedbyTime;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.RejectedByNoStock;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.Refunded;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.RefundOrder(It.IsAny<OrderCountryPatchCommand>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.AcceptedCRA;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.AcceptCRA(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServiceMO: false);
            orderStatus = OrderStatusEnum.Signed;

            //Act
            result = await service.Object.MarketplaceOrder(orderStatus, FillOrder(order), "", null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.ChangeOrderStatus(It.IsAny<OrderPatchCommandBase>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<List<string>>()), Times.Once);
        }
        [Fact]
        public async Task ProcessPartnerOrder_WithDependingTheOrderStatus_ShouldCallCorrectMethod()
        {
            //Arrange
            var order = FillOrderSQL(partnerType: false);
            var service = CreateDefaultServices(mockServicePPO: false);
            var orderStatus = OrderStatusEnum.Validated;

            //Act
            var result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.ValidateOrderAsync(It.IsAny<OrderCountryPatchCommand>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.DeniedCRA;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateDeniedCRAEmail(It.IsAny<OrderCountryPatchCommand>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.RejectedbyALD;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.RejectedbyMarketplace;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.RejectedbyCustomer;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.RejectedbyTime;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.RejectedByNoStock;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>()), Times.Once);
            service.Verify(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>()), Times.Once);



            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.Refunded;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.RefundOrder(It.IsAny<OrderCountryPatchCommand>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.AcceptedCRA;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.AcceptCRA(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<string>(), It.IsAny<bool>(),
                    It.IsAny<bool>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.ConfirmedToCustomer;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.DispatchOrder(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<OrderStatusEnum>(), It.IsAny<bool>(),
                    It.IsAny<bool>()), Times.Once);


            //Arrange
            service = CreateDefaultServices(mockServicePPO: false);
            orderStatus = OrderStatusEnum.CreditRiskInitiated;

            //Act
            result = await service.Object.ProcessPartnerOrder(orderStatus, FillOrder(order), "", false, null);

            //Assert
            result.Result.Should().Be(ResultCodes.Ok);
            service.Verify(prop => prop.ChangeOrderStatus(It.IsAny<OrderPatchCommandBase>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<List<string>>()), Times.Once);



        }
        [Fact]
        public async Task GenerateDeniedCRAEmail_WithNoOrderEmail_ShouldReturnNull()
        {
            //Arrange
            Mock<IOrderRepository> orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Returns((OrderEmailData)null);
            var service = CreateDefaultServices(orderRepoParam: orderRepo, mockGenerateEmails: false);
            //Act
            var result = await service.Object.GenerateCancelOrderEmail(FillOrder());
            //Assert
            _emailFactory.Verify(prop => prop.GenerateCancelEmail(It.IsAny<OrderEmailData>()), Times.Never);
            result.Should().Be((null, null));


            //Arrange
            orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Throws<Exception>();
            service = CreateDefaultServices(orderRepoParam: orderRepo, mockGenerateEmails: false);
            //Act
            result = await service.Object.GenerateCancelOrderEmail(FillOrder());
            //Assert
            _emailFactory.Verify(prop => prop.GenerateCancelEmail(It.IsAny<OrderEmailData>()), Times.Never);
            result.Should().Be((null, null));


            //Arrange
            orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Returns(new OrderEmailData());
            service = CreateDefaultServices(orderRepoParam: orderRepo, mockGenerateEmails: false);
            //Act
            result = await service.Object.GenerateCancelOrderEmail(FillOrder());
            //Assert
            _emailFactory.Verify(prop => prop.GenerateCancelEmail(It.IsAny<OrderEmailData>()), Times.Once);
            result.Should().NotBeNull("It works");

        }
        [Fact]
        public void GenerateCancelOrderEmail_WithNoCancelationReason_ShouldOrderHasDefault()
        {
            //Arrange,
            var orderSQL = FillOrderSQL(orderStatus: OrderStatusEnum.DeniedCRA);
            orderSQL.OrderFactInfo.CancelationReason = "Some cancellation reason";
            var order = FillOrder(orderSQL);
            Mock<IOrderRepository> orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Returns((OrderEmailData)null);
            var service = CreateDefaultServices(orderRepoParam: orderRepo, mockGenerateEmails: false);
            //Act
            var result = service.Object.GenerateDeniedCRAEmail(order);
            //Assert
            order.CancelationReason.Should().Be("Some cancellation reason");

            //Arrange
            orderSQL = FillOrderSQL(orderStatus: OrderStatusEnum.DeniedCRA);
            orderSQL.OrderFactInfo.CancelationReason = string.Empty;
            order = FillOrder(orderSQL);
            //Act
            result = service.Object.GenerateDeniedCRAEmail(order);
            //Assert
            order.CancelationReason.Should().Be(InfrastructureConstants.DEFAULT_CANCELATION_REASON);
        }

        [Fact]
        public void HandleModifiedFields_WithNoOldValuesAndNoReturnInfo_ShouldReturnEmptyList()
        {
            //Arrange
            var order = FillOrderSQL();
            Mock<IOrderRepository> orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderMarketplace(It.IsAny<int>())).Returns(MarketplaceEnum.ALDFlex.MarketplaceId);

            var service = CreateDefaultServices(orderRepo);
            string textToLog = string.Empty;
            var result = service.Object.HandleModifiedFields("ES", FillOrderPartner(order),true, null, null, null, out textToLog);

            //Assert
            result.Should().BeEmpty();
        }
        [Fact]
        public void HandleModifiedFields_WithNoPartnerAction_ShouldReturnEmptyList()
        {
            //Arrange
            var service = CreateDefaultServices();
            string textToLog = string.Empty;

            //Act
            var result = service.Object.HandleModifiedFields("ES", null, true, null, null, null, out textToLog);

            //Assert
            result.Should().BeEmpty();
        }
        [Fact]
        public void HandleModifiedFields_WithALdFlex_ShouldModifiedFieldsIncludeOld()
        {
            //Arrange
            Dictionary<string, string> olderValues = new Dictionary<string, string>();
            olderValues.Add(nameof(OrderModel.InsuranceReference).ToString(), "");
            var order = FillOrderSQL();
            order.SetOrderPartnerInfo(null, null, "123", null, null);
            Mock<IOrderRepository> orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderMarketplace(It.IsAny<int>())).Returns(MarketplaceEnum.ALDFlex.MarketplaceId);
            var service = CreateDefaultServices(orderRepo);
            string textToLog = string.Empty;

            //Act
            var result = service.Object.HandleModifiedFields("ES", FillOrderPartner(order), true, null, null, null, out textToLog);

            //Assert
            result.ForEach(p => p.Should().Contain("Old"));



            //Arrange
            olderValues = new Dictionary<string, string>()
            {
                { nameof(OrderModel.InsuranceReference),""}
            };
            order = FillOrderSQL();
            order.SetOrderPartnerInfo(null, null, "123", null, null);

            orderRepo = new Mock<IOrderRepository>();
            //No ALDFLEX
            orderRepo.Setup(p => p.GetOrderMarketplace(It.IsAny<int>())).Returns(MarketplaceEnum.CarMarket.MarketplaceId);
            service = CreateDefaultServices(orderRepo);
            textToLog = string.Empty;
            //Act
            result = service.Object.HandleModifiedFields("ES", FillOrderPartner(order), true, null, null, null, out textToLog);

            //Assert
            result.ForEach(p => p.Should().NotContain("Old"));
        }
        [Fact]
        public void HandleModifiedFields_WithDifferentReturnIngo_ShouldModifiedFieldsIncludeIt()
        {
            //Arrange           
            var order = FillOrderPartner();

            Mock<IOrderRepository> orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderMarketplace(It.IsAny<int>())).Returns(MarketplaceEnum.ALDFlex.MarketplaceId);

            var service = CreateDefaultServices(orderRepo);
            string textToLog = string.Empty;
            var result = service.Object.HandleModifiedFields("ES", order, true, null, null, null, out textToLog);

            //Assert
            result.ForEach(p => p.Should().Contain("Old"));

        }
        [Fact]
        public void ValidatePatchInformation_WithBadStatuses_ShouldReturnFalse()
        {
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation("FAKE", patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse();


            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = "FAKE"
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse();


            //Arrange
            patchOrder = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            Action act = () => service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            act.Should().Throw<ArgumentNullException>();
        }

        [Fact]
        public void ValidatePatchInformation_WithBadContractInfo_ShouldReturnFalse()
        {
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                ContractStatus = "FAKE"
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse();

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                ContractStatus = ContractStatus.Expired.Code
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue();
        }
        [Fact]
        public void ValidatePatchInformation_WithSettingContractAgreedEndDateAndNotSigned_ShouldReturnFalse()
        {
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Signed.Code,
                ContractAgreedEndDate = DateTime.Now
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("Old signed let include it");

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                ContractAgreedEndDate = DateTime.Now
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Signed.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("New one signed let include it");

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                ContractAgreedEndDate = DateTime.Now
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("No one is signed");
        }


        [Fact]
        public void ValidatePatchInformation_WithSettingCancelationReasonAndNotCancelled_ShouldReturnFalse()
        {
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.RejectedbyALD.Code,
                CancelationReason = "test"
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("New cancelled let include it");

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                CancelationReason = "test"
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.RejectedbyALD.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("Old one cancelled let include it");

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                CancelationReason = "test"
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("No one is cancelled");
        }
        [Fact]
        public void ValidatePatchInformation_WithSettingReturnReasonAndNotReturned_ShouldReturnFalse()
        {
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.ReturnRequested.Code,
                ReturnReason = "test"
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("New ReturnRequested let include it");

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                ReturnReason = "test"
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequested.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("Old one ReturnRequested let include it");

            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Validated.Code,
                ReturnReason = "test"
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Validated.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("No one is returned");


            //Arrange
            patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.ReturnRequested.Code,
                ReturnReason = null
            };
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.Delivered.Code, patchOrder, false, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("Return reason mandatory when requested");
        }
        [Fact]
        public void ValidatePatchInformation_WithPartnerDeliveryDateConfirmedSomeInformationRequired_ShouldReturnFalse()
        {
            bool WITHPARTNER = true;
            //Arrange
            OrderModelPatchPartnerDto patchOrder = FillPatchOrder();
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("All information was included");

            //Arrange
            patchOrder = FillPatchOrder();
            patchOrder.NumberPlate = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("NumberPlate mandatory");

            //Arrange
            patchOrder = FillPatchOrder();
            patchOrder.ContractId = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("ContractId mandatory");


            //Arrange
            patchOrder = FillPatchOrder();
            patchOrder.IBAN = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("IBAN mandatory");


            //Arrange
            patchOrder = FillPatchOrder();
            patchOrder.VehicleReadinessDate = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("VehicleReadinessDate mandatory");


            //Arrange
            patchOrder = FillPatchOrder();
            patchOrder.EstimatedDeliveryDate = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("EstimatedDeliveryDate mandatory");


        }

        private static OrderModelPatchPartnerDto FillPatchOrder()
        {
            return new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.DeliveryDateConfirmed.Code,
                NumberPlate = "test",
                ContractId = "1",
                IBAN = "123456",
                VehicleReadinessDate = DateTime.Now,
                EstimatedDeliveryDate = DateTime.Now
            };
        }

        [Fact]
        public void ValidatePatchInformation_WithPartnerDeliverySomeInformationRequired_ShouldReturnFalse()
        {
            bool WITHPARTNER = true;
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.Delivered.Code,
                EstimatedDeliveryDate = new DateTime(2020, 1, 1),
                ContractId = "1",
                NumberPlate = "123",
                IBAN = "-",
                VehicleReadinessDate = new DateTime(2020, 1, 1),
                KMatDelivery = "123"
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().BeEmpty("From CToC to delivery with partner");
            result.Should().BeTrue("All information was included");

            //Arrange
            patchOrder.KMatDelivery = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("KMatDelivery mandatory");
        }


        [Fact]
        public void ValidatePatchInformation_WithReturnedCarFlow_ShouldBeValidated()
        {
            bool WITHPARTNER = true;
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.ReturnedCarCollected.Code,
                ReturnOutcome = ReturnOutcomeEnum.Approved.ToString().ToLower()
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("Approved to go to the ReturnedCarCollected status");

            //Arrange
            patchOrder.ReturnOutcome = ReturnOutcomeEnum.Declined.ToString().ToLower();
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ConfirmedToCustomer.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("ReturnOutCome should be Approved");
        }
        [Fact]
        public void ValidatePatchInformation_WithReturnRequestedFromReturnRequestInformedCarFlow_ShouldBeValidated()
        {
            bool WITHPARTNER = true;
            //Arrange
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.ReturnRequested.Code,
                ReturnReason = "Return reason",
                ReturnOutcome = ReturnOutcomeEnum.Declined.ToString().ToLower()
            };
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("Approved to go to the ReturnedCarCollected status");

            //Arrange
            patchOrder.ReturnOutcome = ReturnOutcomeEnum.Approved.ToString().ToLower();
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("ReturnOutCome should be Declined");
        }
        [Fact]
        public void ValidatePatchInformation_WithReturnRequestInformedSomeInfo_ShouldBeIncluded()
        {
            bool WITHPARTNER = true;
            //Arrange
            OrderModelPatchPartnerDto patchOrder = FillPatchOrderReturnRequest();
            var service = CreateDefaultServices();
            Dictionary<string, string> errors = new Dictionary<string, string>();
            //Act
            var result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().BeEmpty();
            result.Should().BeTrue("All required info was included");

            //Arrange
            patchOrder = FillPatchOrderReturnRequest();
            patchOrder.ReturnOutcome = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("ReturnOutCome should be included");

            //Arrange
            patchOrder = FillPatchOrderReturnRequest();
            patchOrder.KMRunatReturnRequestDay = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("KMRunatReturnRequestDay should be included");

            //Arrange
            patchOrder = FillPatchOrderReturnRequest();
            patchOrder.DamageConditions = null;
            service = CreateDefaultServices();
            errors = new Dictionary<string, string>();
            //Act
            result = service.Object.ValidatePatchInformation(OrderStatusEnum.ReturnRequestInformed.Code, patchOrder, WITHPARTNER, out errors);
            //Assert
            errors.Should().NotBeEmpty();
            result.Should().BeFalse("DamageConditions should be included");
        }

        private static OrderModelPatchPartnerDto FillPatchOrderReturnRequest()
        {
            OrderModelPatchPartnerDto patchOrder = new OrderModelPatchPartnerDto()
            {
                OrderStatus = OrderStatusEnum.ReturnRequestInformed.Code,
                KMRunatReturnRequestDay = "123",
                ReturnOutcome = ReturnOutcomeEnum.Declined.ToString().ToLower(),
                DamageConditions = "dc",
                //This comes from previous statuses
                ReturnReason = "-"
            };
            return patchOrder;
        }
        private static OrderSQL FillOrderSQL(bool partnerType = true, OrderStatusEnum orderStatus = null)
        {
            var order = new OrderSQL()
            {
                OrderPartnerInfo = new OrderPartnerInfoSQL(),
                OrderFactInfo = new OrderFactInfoSQL(),
                OrderContractInfo = new OrderContractInfoSQL(),
                OrderReturnInfo = new OrderReturnInfoSQL(),
                OrderAmazonInfo = new OrderAmazonInfoSQL(),
                OmegaId = "123",
                CountryURI = "www.uri.es",
                OrderStatus = orderStatus!=null ? orderStatus.Code : OrderStatusEnum.Validated.Code,
                OrderHeader = new OrderHeaderSQL()
                {
                    CustomerInformation = new CustomerSQL()
                    {
                        Email = "mail@mail.es"
                    },
                    CountryDelegation = new CountryDelegationSQL(new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"), partnerType ? MarketplaceDelegationFactory.NewALDFLEXMarketplaceDelegation() : MarketplaceDelegationFactory.NewMockMarketplaceDelegation())
                },
                Campaign = new CampaignSQL()
                {
                    CampaignGroup = new CampaignGroupSQL()
                    {
                        Id = 7
                    }
                }
            };
            return order;
        }
        private static OrderCountryPatchCommand FillOrder(OrderSQL order = null, OrderStatusEnum orderStatus = null, string marketplaceId = "Mock")
        {                   
            return MapPatchCommandFromOrderSQL(order??FillOrderSQL(orderStatus : orderStatus), "Processed", marketplaceId, true);
        }
        private static OrderPartnerPatchCommand FillOrderPartner(OrderSQL order = null)
        {
            return MapPatchCommandPartnerFromOrderSQL(order ?? FillOrderSQL(), "Processed", "Mock", true);
        }
        private static OrderPartnerPatchCommand MapPatchCommandPartnerFromOrderSQL(OrderSQL orderSQL, string olderStatus, string marketplaceId, bool isPartnerOrder)
        {
            return new OrderPartnerPatchCommand(orderSQL.Id, orderSQL.OrderHeader.CountryDelegation.Id, orderSQL.TermInMonths, orderSQL.MonthFee ?? 0, orderSQL.OrderStatus, olderStatus,
            new OrderInfoSB()
            {
                CountryCode = orderSQL.OrderHeader.CountryDelegation.Owner.CountryCode,
                CampaignId = orderSQL.Campaign.OmegaId,
                OrderStatus = orderSQL.OrderStatus,
                OrderHeaderStatus = orderSQL.OrderHeader.OrderStatus,
                CampaignGroupId = orderSQL.Campaign.CampaignGroup.Id.ToString(),
                LastUpdateDate = orderSQL.OrderHeader.LastUpdateDate,
                PurchaseDate = orderSQL.OrderHeader.PurchaseDate,
                NumberOfOrderItems = orderSQL.OrderHeader.NumberOfOrderItems,
                PartnerOrderId = orderSQL.OrderHeader.AmazonOrderId,
                PartnerOrderItemId = orderSQL.AmazonItemOrderId,
                Quantity = orderSQL.Quantity,
                OmegaOrderId = orderSQL.OmegaId,
                MonthFee = orderSQL.MonthFee,
                YearKms = orderSQL.YearKms,
                TermInMonths = orderSQL.TermInMonths,
                Price = orderSQL.Price,
                PricingId = orderSQL.PricingId,
                OptionValue = orderSQL.OptionValue,
                MarketplaceId = marketplaceId
            }, orderSQL.OmegaId, isPartnerOrder, 
            orderSQL.OrderReturnInfo != null ? new OrderPartnerPatchCommand.ReturnInfoOrderCountryPatch(
             orderSQL.OrderReturnInfo.ReturnDate,
             orderSQL.OrderReturnInfo.Address1,
             orderSQL.OrderReturnInfo.Address2,
             orderSQL.OrderReturnInfo.Address3,
             orderSQL.OrderReturnInfo.Address4,
             orderSQL.OrderReturnInfo.City,
             orderSQL.OrderReturnInfo.PostCode,
             orderSQL.OrderReturnInfo.BusinessName,
             orderSQL.OrderReturnInfo.FulfilmentType,
             orderSQL.OrderReturnInfo.LocationCode,
             orderSQL.OrderReturnInfo.Phone,
            orderSQL.OrderReturnInfo.StateOrRegion) : null,
            orderSQL.OrderPartnerInfo.InsuranceReference);
        }
        private static OrderCountryPatchCommand MapPatchCommandFromOrderSQL(OrderSQL orderSQL, string olderStatus, string marketplaceId, bool isPartnerOrder)
        {
            return new OrderCountryPatchCommand(orderSQL.Id, orderSQL.OrderHeader.CountryDelegation.Id, orderSQL.TermInMonths, orderSQL.MonthFee ?? 0, orderSQL.OrderStatus, olderStatus,
            new OrderInfoSB()
            {
                CountryCode = orderSQL.OrderHeader.CountryDelegation.Owner.CountryCode,
                CampaignId = orderSQL.Campaign.OmegaId,
                OrderStatus = orderSQL.OrderStatus,
                OrderHeaderStatus = orderSQL.OrderHeader.OrderStatus,
                CampaignGroupId = orderSQL.Campaign.CampaignGroup.Id.ToString(),
                LastUpdateDate = orderSQL.OrderHeader.LastUpdateDate,
                PurchaseDate = orderSQL.OrderHeader.PurchaseDate,
                NumberOfOrderItems = orderSQL.OrderHeader.NumberOfOrderItems,
                PartnerOrderId = orderSQL.OrderHeader.AmazonOrderId,
                PartnerOrderItemId = orderSQL.AmazonItemOrderId,
                Quantity = orderSQL.Quantity,
                OmegaOrderId = orderSQL.OmegaId,
                MonthFee = orderSQL.MonthFee,
                YearKms = orderSQL.YearKms,
                TermInMonths = orderSQL.TermInMonths,
                Price = orderSQL.Price,
                PricingId = orderSQL.PricingId,
                OptionValue = orderSQL.OptionValue,
                MarketplaceId = marketplaceId
            },          
            orderSQL.OmegaId,
            isPartnerOrder,
            orderSQL.OrderAmazonInfo.AmazonBillingAgreementId,
            orderSQL.OrderFactInfo.VehicleReadinessDate,
            orderSQL.OrderFactInfo.KMRunatReturnRequestDay,
            orderSQL.AmountToRefund,
            orderSQL.OrderFactInfo.EstimatedDeliveryDate,           
            orderSQL.OrderPartnerInfo.IBAN,
            new OrderCountryPatchCommand.DeliveryInformationCommand(orderSQL.OrderFactInfo.KMatDelivery, orderSQL.OrderFactInfo.DeliveryDate),
            orderSQL.OrderPartnerInfo.NumberPlate,
            orderSQL.OrderFactInfo.DamageConditions,
            orderSQL.OrderFactInfo.ReturnOutcome,
            orderSQL.OrderFactInfo.ReturnOutcomeDay,
            orderSQL.OrderContractInfo.ContractId,
            orderSQL.OrderContractInfo.ContractAgreedEndDate,
            orderSQL.OrderContractInfo.ContractEarlyTerminationDate,
            orderSQL.OrderContractInfo.ContractStatus,
            orderSQL.OrderFactInfo.ReturnReason,
            orderSQL.OrderFactInfo.CancelationReason,
            orderSQL.CountryURI,           
            new OrderCountryPatchCommand.CustomerInformationOrderCountryPatch(orderSQL.OrderHeader.CustomerInformation.StreetType, orderSQL.OrderHeader.CustomerInformation.StreetName, orderSQL.OrderHeader.CustomerInformation.Province,
                orderSQL.OrderHeader.CustomerInformation.Nationality,
                orderSQL.OrderHeader.CustomerInformation.BirthDate,
                orderSQL.OrderHeader.CustomerInformation.Gender,
                new ParsedName() { GivenName = orderSQL.OrderHeader.CustomerInformation.GivenName, MiddleName = orderSQL.OrderHeader.CustomerInformation.MiddleName, Surname2 = orderSQL.OrderHeader.CustomerInformation.Surname2, Surname1 = orderSQL.OrderHeader.CustomerInformation.Surname1 },
                 new ParsedName() { GivenName = orderSQL.OrderHeader.CustomerInformation.BuyerGivenName, MiddleName = orderSQL.OrderHeader.CustomerInformation.BuyerMiddleName, Surname2 = orderSQL.OrderHeader.CustomerInformation.BuyerSurname2, Surname1 = orderSQL.OrderHeader.CustomerInformation.BuyerSurname1 },
                orderSQL.OrderHeader.CustomerInformation.Email,
                orderSQL.OrderHeader.CustomerInformation.AddressType,
                orderSQL.OrderHeader.CustomerInformation.County,
                orderSQL.OrderHeader.CustomerInformation.CountryCode,
                orderSQL.OrderHeader.CustomerInformation.StateOrRegion,
                orderSQL.OrderHeader.CustomerInformation.PostalCode,
                orderSQL.OrderHeader.CustomerInformation.District,
                orderSQL.OrderHeader.CustomerInformation.City,
                orderSQL.OrderHeader.CustomerInformation.AddressLine4,
                orderSQL.OrderHeader.CustomerInformation.AddressLine3,
                orderSQL.OrderHeader.CustomerInformation.AddressLine2,
                orderSQL.OrderHeader.CustomerInformation.AddressLine1,
                orderSQL.OrderHeader.CustomerInformation.Name,
                orderSQL.OrderHeader.CustomerInformation.Phone,
                orderSQL.OrderHeader.CustomerInformation.BuyerName,
                orderSQL.OrderHeader.CustomerInformation.Occupation,
                orderSQL.OrderHeader.CustomerInformation.IdCard),
            orderSQL.OrderPartnerInfo.InsuranceReference
            );
        }

        [Theory]
        [InlineData("processed", "validated", true)]
        [InlineData("validated", "open", true)]
        [InlineData("open", "creditrisk-initiated", true)]
        [InlineData("creditrisk-initiated", "in-analysis", true)]
        [InlineData("in-analysis", "waiting-for-customer", true)]
        [InlineData("creditrisk-initiated", "accepted", true)]
        [InlineData("creditrisk-initiated", "denied", true)]
        [InlineData("denied", "accepted", true)]
        [InlineData("accepted", "pending-signature", true)]
        [InlineData("pending-signature", "signed", true)]
        [InlineData("signed", "approved-by-country", true)]
        [InlineData("approved-by-country", "confirmed-to-customer", true)]
        [InlineData("confirmed-to-customer", "delivery-date-confirmed", true)]
        [InlineData("delivery-date-confirmed", "delivered", true)]
        [InlineData("open", "validated", false)]
        //Internal
        [InlineData("validated", "Email open", false)]
        //Not allowed to cancel
        [InlineData("cancelled-after-dispatched", "rejected-by-ald", false)]
        //Fake status
        [InlineData("validated", "fake", false)]
        //Fake status
        [InlineData("fake", "validated", false)]

        public void ValidatePatch_WithCorrectStatus_ShouldWorks(string initialStatus, string finalStatus, bool expected)
        {
            var orderService = CreateDefaultServices();
            string error = string.Empty;
            var result = orderService.Object.ValidatePatch(initialStatus, finalStatus, out error);
            result.Should().Be(expected);
            if (!result)
            {
                error.Should().NotBeEmpty();
            }
        }
        [Fact]
        public void AcceptCRA_WithOlderStatus_ShouldCallAcceptCreditFromDenied()
        {
            //Arrange
            var olderStatus = OrderStatusEnum.DeniedCRA.Code;
            var service = CreateDefaultServices(mockAcceptCRAOrder: false, mockServiceCOS:true);
            service.Setup(p => p.AcceptCreditFromDenied(It.IsAny<OrderCountryPatchCommand>())).Returns(new ProcessResult(ResultCodes.Ok, ""));

            //Act
            service.Object.AcceptCRA(FillOrder(), olderStatus, false, false);

            //Assert
            service.Verify(p => p.AcceptCreditFromDenied(It.IsAny<OrderCountryPatchCommand>()));


            //Arrange
            olderStatus = OrderStatusEnum.CreditRiskInitiated.Code;
            service = CreateDefaultServices(mockAcceptCRAOrder: false);
            service.Setup(p => p.AcceptCreditFromDenied(It.IsAny<OrderCountryPatchCommand>())).Returns(new ProcessResult(ResultCodes.Ok, ""));

            //Act
            service.Object.AcceptCRA(FillOrder(), olderStatus, false, false);

            //Assert
            service.Verify(p => p.ChangeOrderStatus(It.IsAny<OrderPatchCommandBase>(),It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<List<string>>()));
        }
        [Fact]
        public void AcceptCreditFromDenied_WithException_ShouldReturnCorrectProcessResult()
        {
            //Arrange
            string swarning = string.Empty;
            string stockWarning = string.Empty;
            Mock<IOrderRepository> orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchBase>(), out swarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Throws<InvalidOperationException>();

            var service = CreateDefaultServices(orderRepoParam: orderReposAux);

            //Act
            var result = service.Object.AcceptCreditFromDenied(FillOrder());

            //Assert
            result.Result.Should().Be(ResultCodes.Conflict, "Because AcceptFromDenied InvalidOperationException");


            //Arrange
            stockWarning = string.Empty;
            orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchBase>(), out swarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(),It.IsAny<OrderStatusEnum>())).Throws<Exception>();

            service = CreateDefaultServices(orderRepoParam: orderReposAux);

            //Act
            result = service.Object.AcceptCreditFromDenied(FillOrder());

            //Assert
            result.Result.Should().Be(ResultCodes.InternalError, "Because AcceptFromDenied Exception");


            //Arrange
            service = CreateDefaultServices();

            //Act
            result = service.Object.AcceptCreditFromDenied(FillOrder());

            //Assert
            result.Result.Should().Be(ResultCodes.Ok,"Because ok");
        }


        [Fact]
        public void RefundOrder_WithException_ShouldReturnCorrectProcessResult()
        {
            //Arrange
            string stockWarning = string.Empty;
            Mock<IOrderRepository> orderReposAux = new Mock<IOrderRepository>();

            orderReposAux.Setup(p => p.RefundOrder(It.IsAny<OrderRefundData>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

            var service = CreateDefaultServices(orderRepoParam: orderReposAux, mockRefundOrder: false);

            //Act
            var result = service.Object.RefundOrder(FillOrder());

            //Assert
            result.Result.Should().Be(ResultCodes.InternalError);

        }
        [Fact]
        public void RefundOrder_WithAmountToRefund_ShouldAddRefund()
        {
            Mock<IOrderRefundRepository> orderRefundRepositoryAux = new Mock<IOrderRefundRepository>();            

            //Arrange
            var service = CreateDefaultServices(orderRefundParam: orderRefundRepositoryAux, mockRefundOrder: false);
            var order = FillOrderSQL();
            order.AmountToRefund = 500;
            order.MonthFee = 500;
            //Act
            var result = service.Object.RefundOrder(FillOrder(order));
            //Assert
            result.Result.Should().Be(ResultCodes.Ok);            

            //Arrange            
            service = CreateDefaultServices(orderRefundParam: _orderRefundRepository, mockRefundOrder: false);
            order = FillOrderSQL();            
            _orderRepository.Setup(p => p.RefundOrder(It.IsAny<OrderRefundData>(), It.IsAny<string>(), It.IsAny<string>())).Throws<InvalidOperationException>();
            //Act
            result = service.Object.RefundOrder(FillOrder(order));
            //Assert
            result.Result.Should().Be(ResultCodes.BadRequest);

            //Arrange            
            service = CreateDefaultServices(orderRefundParam: _orderRefundRepository, mockRefundOrder: false);
            order = FillOrderSQL();            
            _orderRepository.Setup(p => p.RefundOrder(It.IsAny<OrderRefundData>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();
            //Act
            result = service.Object.RefundOrder(FillOrder(order));
            //Assert
            result.Result.Should().Be(ResultCodes.InternalError, "Internal error");

        }

        [Fact]
        public void RejectOrder_WithException_ShouldReturnCorrectProcessResult()
        {
            //Arrange
            string stockWarning = string.Empty;
            Mock<IOrderRepository> orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderRejectionData>(), out stockWarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Throws<Exception>();
            var service = CreateDefaultServices(orderRepoParam: orderReposAux, mockRejectOrder: false);
            var order = FillOrder();
            //Act
            var result = service.Object.RejectOrder(new OrderRejectCommand(order.Id,order.OmegaId,order.OrderStatus,order.CancelationReason),null,null,null,false);
            //Assert
            result.Result.Should().Be(ResultCodes.InternalError);



            //Arrange
            orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderRejectionData>(), out stockWarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Throws<ArgumentNullException>();
            service = CreateDefaultServices(orderRepoParam: orderReposAux, mockRejectOrder: false);
            //Act
            result = service.Object.RejectOrder(new OrderRejectCommand(order.Id, order.OmegaId, order.OrderStatus, order.CancelationReason), null, null, null, false);
            //Assert
            result.Result.Should().Be(ResultCodes.BadRequest);

            //Arrange
            stockWarning = string.Empty;
            service = CreateDefaultServices(mockRejectOrder: false);
            //Act
            result = service.Object.RejectOrder(new OrderRejectCommand(order.Id, order.OmegaId, order.OrderStatus, order.CancelationReason), null, null, null, false);
            //Assert
            result.Result.Should().Be(ResultCodes.Ok);

        }
        [Fact]
        public void DispatchOrder_WithException_ShouldReturnCorrectProcessResult()
        {
            //Arrange
            string swarning = string.Empty;
            string stockWarning = string.Empty;
            Mock<IOrderRepository> orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchDispatchedActionData>(), out swarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Throws<Exception>();
            var service = CreateDefaultServices(orderRepoParam: orderReposAux, mockDispatchOrder: false);
            //Act
            var result = service.Object.DispatchOrder(FillOrder(), OrderStatusEnum.ConfirmedToCustomer, true, false);
            //Assert
            result.Result.Should().Be(ResultCodes.InternalError);



            //Arrange
            stockWarning = string.Empty;
            orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchDispatchedActionData>(), out swarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Throws<ArgumentException>();
            service = CreateDefaultServices(orderRepoParam: orderReposAux, mockDispatchOrder: false);
            //Act
            result = service.Object.DispatchOrder(FillOrder(),OrderStatusEnum.ConfirmedToCustomer,true,false);
            //Assert
            result.Result.Should().Be(ResultCodes.BadRequest);


            //Arrange
            stockWarning = string.Empty;
            service = CreateDefaultServices(mockDispatchOrder: false);
            orderReposAux = new Mock<IOrderRepository>();
            //Act
            result = service.Object.DispatchOrder(FillOrder(), OrderStatusEnum.ConfirmedToCustomer, true, false);
            //Assert
            result.Result.Should().Be(ResultCodes.Ok);

        }

        [Fact]
        public async Task ValidateOrder_WithNoParameters_ShouldReturnBadRequest()
        {
            //Arrange - order without countryUri, badrequest
            string stockWarning = string.Empty;
            var service = CreateDefaultServices(mockValidateOrder: false);
            var order = FillOrderSQL();
            order.CountryURI = null;
            //Act
            var result = await service.Object.ValidateOrderAsync(FillOrder(order));
            //Assert
            result.Result.Should().Be(ResultCodes.BadRequest);

        }

        [Fact]
        public async Task ValidateOrder_WithErrorRetrievingInfo_ShouldReturnInternalError()
        {
            //Arrange
            string swarning = string.Empty;
            string stockWarning = string.Empty;
            Mock<IOrderRepository> orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Throws<Exception>();
            var service = CreateDefaultServices(orderRepoParam: orderReposAux, mockValidateOrder: false);
            var order = FillOrder();
            //order.SetOrderFactInfo(null, null, null, null, null, null, null, null, null, null, null);
            //Act
            var result = await service.Object.ValidateOrderAsync(order);
            //Assert
            result.Result.Should().Be(ResultCodes.InternalError);



            //Arrange - No OrderEmail Data
            orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Returns((OrderEmailData)null);
            service = CreateDefaultServices(orderRepoParam: orderReposAux, mockValidateOrder: false);
            //Act
            result = await service.Object.ValidateOrderAsync(order);
            //Assert
            result.Result.Should().Be(ResultCodes.InternalError);


            //Arrange - UpdateWithRequest with error
            orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchDataBase>(), out swarning, It.IsAny<OrderChangeInfo>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Throws<Exception>();
            service = CreateDefaultServices(orderRepoParam: orderReposAux, mockValidateOrder: false);
            //Act
            result = await service.Object.ValidateOrderAsync(FillOrder());
            //Assert
            result.Result.Should().Be(ResultCodes.InternalError);


            //Arrange - ALDFlex
            string body = string.Empty;
            orderReposAux = new Mock<IOrderRepository>();
            orderReposAux.Setup(p => p.ManageChangeOrderStatus(It.IsAny<OrderPatchDataBase>(), out swarning, It.IsAny<OrderChangeInfo>(),It.IsAny<string>(), It.IsAny<string>(), It.IsAny<OrderStatusEnum>())).Returns(true);
            orderReposAux.Setup(p => p.GetOrderEmailById(It.IsAny<string>(), It.IsAny<EmailTypeEnum>(), It.IsAny<bool>())).Returns(new OrderEmailData());
            _emailFactory = new Mock<IEmailFactory>();
            _emailFactory.Setup(x => x.GenerateOrderValidationEmail(It.IsAny<OrderEmailData>())).ReturnsAsync(new EmailSQLData(null, null, null, null, null, 0, null, 0, null));
            service = CreateDefaultServices(orderRepoParam: orderReposAux, mockValidateOrder: false);
            //Act
            result = await service.Object.ValidateOrderAsync(FillOrder(marketplaceId: MarketplaceEnum.ALDFlex.MarketplaceId));
            //Assert          
            _emailFactory.Verify(prop => prop.GenerateOrderValidationEmail(It.IsAny<OrderEmailData>()), Times.Never,"Its ALDFLEX");
            result.Result.Should().Be(ResultCodes.Ok,"No email sent");



            //Arrange - sms with error, only write log
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _emailFactory = new Mock<IEmailFactory>();
            _emailFactory.Setup(x => x.GenerateOrderValidationEmail(It.IsAny<OrderEmailData>())).ReturnsAsync((new EmailSQLData("", "", "", "", "", 0, null, 0, null)));
            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true);
            Mock<ISmsService> smsServiceAux = new Mock<ISmsService>();
            smsServiceAux.Setup(p => p.SendMessageAsync(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), body)).Throws<ArgumentException>();
            service = CreateDefaultServices(smsServiceParam: smsServiceAux, mockValidateOrder: false);
            //Act
            result = await service.Object.ValidateOrderAsync(FillOrder());
            //Assert
            _plasmaLogger.Verify();
            _emailFactory.Verify(prop => prop.GenerateOrderValidationEmail(It.IsAny<OrderEmailData>()), Times.AtLeastOnce);
            result.Result.Should().Be(ResultCodes.Ok, "sms with error, only write log");

            //Arrange - sms with error, only write log
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true);
            smsServiceAux = new Mock<ISmsService>();
            smsServiceAux.Setup(p => p.SendMessageAsync(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), body)).Throws<Exception>();
            service = CreateDefaultServices(smsServiceParam: smsServiceAux,mockValidateOrder: false);
            //Act
            result = await service.Object.ValidateOrderAsync(FillOrder());
            //Assert
            _plasmaLogger.Verify();
            result.Result.Should().Be(ResultCodes.Ok, "sms with error, only write log");


            //Arrange
            service = CreateDefaultServices(mockValidateOrder: false);
            //Act
            result = await service.Object.ValidateOrderAsync(FillOrder());
            //Assert
            result.Result.Should().Be(ResultCodes.Ok);

        }



        private Mock<OrderService> CreateDefaultServices(Mock<IOrderRepository> orderRepoParam = null, Mock<ICountryDelegationRepository> countryDelegationRepoParam = null,
Mock<ISmsService> smsServiceParam = null, Mock<IOrderRefundRepository> orderRefundParam = null, bool mockServiceCOS = true, bool mockServicePPO = true, bool mockServiceMO = true, bool mockHandleModifiedFields = true,
            bool mockValidateOrder = true,
            bool mockDispatchOrder = true,
            bool mockRefundOrder = true,
            bool mockRejectOrder = true,
            bool mockAcceptCRAOrder = true,
            bool mockDifferent = true,
            bool mockGenerateEmails = true
            )
        {
            Mock<IEntityEvolutionRepository> entityEvolutionRepository = new Mock<IEntityEvolutionRepository>();
            Mock<FluentValidation.IValidator<OrderActivationCreateCommand>> orderActivateValidator = new Mock<FluentValidation.IValidator<OrderActivationCreateCommand>>();
            Mock<FluentValidation.IValidator<OrderExchangeCreateCommand>> orderExchangeValidator = new Mock<FluentValidation.IValidator<OrderExchangeCreateCommand>>();
            Mock<FluentValidation.IValidator<OrderReminderCommand>> orderReminderCommandValidator = new Mock<FluentValidation.IValidator<OrderReminderCommand>>();
            Mock<IOrderQueries> orderQueryMock = new Mock<IOrderQueries>();
            orderReminderCommandValidator.Setup(p => p.Validate(It.IsAny<OrderReminderCommand>())).Returns(new ValidationResult());
            orderActivateValidator.Setup(p => p.Validate(It.IsAny<OrderActivationCreateCommand>())).Returns(new ValidationResult());
			var _httpClientFactory = new Mock<IHttpClientFactory>();
			var service = new Mock<OrderService>(_plasmaLogger.Object, _stockManagement.Object, _mapper.Object, orderRepoParam?.Object ?? _orderRepository.Object, _amzPayLoginRepository.Object,
                _serviceBusMessageRepository.Object, orderRefundParam?.Object ?? _orderRefundRepository.Object, _mailsService.Object, _emailRepository.Object, _configuration.Object,
                _serviceSettings, countryDelegationRepoParam?.Object ?? _countryDelegationRepository.Object, _emailFactory.Object, _customerServiceInfoServices.Object,
                smsServiceParam?.Object ?? _smsService.Object, _transactionRepository.Object, _ownerRepository.Object, topicSender.Object, _modifiedFieldsClient.Object,
                _campaignRepository.Object, entityEvolutionRepository.Object, orderActivateValidator.Object, orderExchangeValidator.Object, orderReminderCommandValidator.Object, orderQueryMock.Object, _httpClientFactory.Object)
            {
                CallBase = true
            };
            string textToLog = string.Empty;
            if (mockHandleModifiedFields)
            {
                service.Setup(p => p.HandleModifiedFields(It.IsAny<string>(),
                    It.IsAny<OrderPartnerPatchCommand>(),
                    It.IsAny<bool>(),
                    It.IsAny<string>(),
                    It.IsAny<Dictionary<string, string>>(),
                    It.IsAny<OrderReturnInfoSQL>(), out textToLog)
                    ).Returns(new List<string>());

            }

            if(mockValidateOrder)
                service.Setup(prop => prop.ValidateOrderAsync(It.IsAny<OrderCountryPatchCommand>())).ReturnsAsync(new ProcessResult(ResultCodes.Ok, ""));
            if(mockDispatchOrder)
                service.Setup(prop => prop.DispatchOrder(It.IsAny<OrderCountryPatchCommand>(),It.IsAny<OrderStatusEnum>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(new ProcessResult(ResultCodes.Ok, ""));
            if(mockRefundOrder)
                service.Setup(prop => prop.RefundOrder(It.IsAny<OrderCountryPatchCommand>())).Returns(new ProcessResult(ResultCodes.Ok, ""));
            if(mockRejectOrder)
                service.Setup(prop => prop.RejectOrder(It.IsAny<OrderRejectCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<EmailSQLData>(), It.IsAny<bool>(), It.IsAny<OrderEmailData>())).Returns(new ProcessResult(ResultCodes.Ok, ""));
            if(mockAcceptCRAOrder)
                service.Setup(prop => prop.AcceptCRA(It.IsAny<OrderCountryPatchCommand>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(new ProcessResult(ResultCodes.Ok, ""));

            if (mockGenerateEmails)
            {
                service.Setup(prop => prop.GenerateCancelOrderEmail(It.IsAny<OrderPatchCommandBase>())).ReturnsAsync((new EmailSQLData(null, null, null, null, null, 0, null, 0, null), new OrderEmailData()));
                service.Setup(prop => prop.GenerateDeniedCRAEmail(It.IsAny<OrderCountryPatchCommand>())).ReturnsAsync((new EmailSQLData(null, null, null, null, null, 0, null, 0, null), new OrderEmailData()));
            }

            service.Setup(prop => prop.SendSBMessageAsync(It.IsAny<OrderPatchCommandBase>(), It.IsAny<List<string>>())).Returns(Task.CompletedTask);
            service.Setup(prop => prop.SendOrderResultsToBus(It.IsAny<List<ProcessBusBase>>(), It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>())).Returns(Task.CompletedTask);


            if (mockServiceCOS)
            {
                service.Setup(p => p.ChangeOrderStatus(It.IsAny<OrderPatchCommandBase>(),
                    It.IsAny<string>(),
                    It.IsAny<bool>(),
                    It.IsAny<bool>(),
                    It.IsAny<List<string>>())
                    ).Returns(new ProcessResult(ResultCodes.Ok, string.Empty));
            }

            if (mockServicePPO)
            {
                service.Setup(p => p.ProcessPartnerOrder(
                    It.IsAny<OrderStatusEnum>(),
                    It.IsAny<OrderPatchCommandBase>(),
                    It.IsAny<string>(),
                    It.IsAny<bool>(),
                    It.IsAny<List<string>>())).ReturnsAsync(new ProcessResult(ResultCodes.Ok, string.Empty));
            }

            if (mockServiceMO)
            {
                service.Setup(p => p.MarketplaceOrder(
                    It.IsAny<OrderStatusEnum>(),
                    It.IsAny<OrderPatchCommandBase>(),
                    It.IsAny<string>(),
                    It.IsAny<List<string>>()
                    )).ReturnsAsync(new ProcessResult(ResultCodes.Ok, string.Empty));
            }

            return service;
        }
    }
}

