Ahora de esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Ald.Omega.Dispatcher.ServiceBus;
using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using AutoMapper;
using Infrastructure;
using Infrastructure.Extensions;
using MarketplaceCommunicator.Factories;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Omega.Business.Models.Order;
using Omega.Business.Partner.Models.Order;

using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.PartnerOrder;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase;
using Ald.Omega.Dispatcher.ServiceBusServices.Interfaces;
using Ald.Omega.Dispatcher.Application.Bases;
using Ald.Omega.Dispatcher.Application;
using Infrastructure.Exceptions;
using Azure.Storage.Queues;
using System.Text.Json;
using AmazonPay;
using Ald.Omega.Dispatcher.Application.Orders;
using Ald.Omega.Dispatcher.ServiceBusServices;
using MarketplaceCommunicator;
using Infraestructure.Enums;
using MarketplaceCommunicator.Helpers;
using DocumentFormat.OpenXml.Math;
using Omega.Business.Reminder;
using Omega.Business.Models.Reminder;
using Omega.Business.Enums;

namespace Ald.Omega.Dispatcher.Application.Services
{
    /// <summary>
    /// Service to manage partnerCampaigns
    /// </summary>
    public class PartnerOrderService : ServiceBase, IPartnerOrderService
    {
        private readonly IStockRepository _stockRepository;
        private readonly IOrderRepository _orderRepository;
        private readonly RepositorySQLServer.Repositories.ICampaignRepository _campaignRepository;
        private readonly IMarketplaceDelegationRepository _marketplaceDelegationRepository;
        private readonly IServiceBusMessageRepository _serviceBusMessageRepository;
        private readonly IOwnerRepository _ownerRepository;
        private readonly ServiceSettings _serviceSettings;
        IHttpClientFactory _httpClientFactory = null;
        private readonly IServiceBusGeneric serviceBusGeneric;
        private readonly IOrderService _orderService;
        private readonly OrderReminderQueueClient _queue;
        private static readonly JsonSerializerOptions _jsonOptions = new JsonSerializerOptions(JsonSerializerDefaults.Web);

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="stockRepository"></param>
        /// <param name="orderRepository"></param>
        /// <param name="mapper"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="campaignRepository"></param>
        /// <param name="marketplaceDelegationRepository"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="ownerRepository"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="httpClientFactory"></param>
        /// <param name="serviceBusGeneric"></param>
        /// /// <param name="queue"></param>
        public PartnerOrderService(IStockRepository stockRepository,
                                    IOrderRepository orderRepository,
                                    IMapper mapper,
                                    Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger,
                                    RepositorySQLServer.Repositories.ICampaignRepository campaignRepository,
                                    IMarketplaceDelegationRepository marketplaceDelegationRepository,
                                    IServiceBusMessageRepository serviceBusMessageRepository,
                                    IOwnerRepository ownerRepository,
                                    IOptions<ServiceSettings> serviceSettings,
                                    IHttpClientFactory httpClientFactory,
                                    IServiceBusGeneric serviceBusGeneric,
                                    IOrderService orderService,
                                    OrderReminderQueueClient queue
                                    ) : base(plasmaLogger, null, mapper, null)
        {
            _stockRepository = stockRepository;
            _orderRepository = orderRepository;
            _campaignRepository = campaignRepository;
            _marketplaceDelegationRepository = marketplaceDelegationRepository;
            _serviceBusMessageRepository = serviceBusMessageRepository;
            _ownerRepository = ownerRepository;
            _serviceSettings = serviceSettings.Value;
            _httpClientFactory = httpClientFactory;
            this.serviceBusGeneric = serviceBusGeneric;
            _orderService = orderService;
            _queue = queue;
        }

        /// <summary>
        /// Create a new order from a partner
        /// </summary>
        /// <param name="partnerOrder"></param>
        /// <param name="warningCampaignToOrderAsignation"></param>
        /// <returns></returns>
        public async Task<(PartnerOrderResponseModel, Dictionary<string, string>)> CreatePartnerOrderAsync(PartnerOrderCreationCommand partnerOrder, Dictionary<string, string> warningCampaignToOrderAsignation)
        {
            CreateBaseOrder(partnerOrder, out warningCampaignToOrderAsignation, out ProcessOrderResults result);
            PartnerOrderResponseModel response;
            try
            {
                response = await FillResponseAfterCreationAsync(partnerOrder, result);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(partnerOrder?.Id, LogCodes.Error, errorDescription: "CreatePartnerOrder,FillResponseAfterCreation. Generic Exception", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return (response, warningCampaignToOrderAsignation);
        }
        /// <summary>
        /// Mapt from command to data
        /// </summary>
        /// <param name="order"></param>       
        /// <returns></returns>
        internal protected OrderHeaderCreationData MapOrderFromPartnerOrder(PartnerOrderCreationCommand order)
        {
            if (order is null)
            {
                throw new ArgumentNullException(nameof(order));
            }
            CustomerSQL customerSQL = null;

            if (order.CustomerInfo != null)
            {
                customerSQL = new CustomerSQL(order.CustomerInfo.AddressLine1, order.CustomerInfo.AddressLine2, order.CustomerInfo.AddressLine3, order.CustomerInfo.AddressLine4,
            //Name and buyername are always the same
            buyerName : order.CustomerInfo.BuyerName, order.CustomerInfo.BuyerGivenName, order.CustomerInfo.BuyerMiddleName, order.CustomerInfo.BuyerSurname1, order.CustomerInfo.BuyerSurname2,
            name : order.CustomerInfo.BuyerName, order.CustomerInfo.BuyerGivenName, order.CustomerInfo.BuyerMiddleName, order.CustomerInfo.BuyerSurname1, order.CustomerInfo.BuyerSurname2,
            order.CustomerInfo.Phone, order.CustomerInfo.City, order.CustomerInfo.CountryCode, order.CustomerInfo.District, order.CustomerInfo.Country, order.CustomerInfo.PostalCode,
            order.CustomerInfo.StateOrRegion, order.CustomerInfo.AddressType, order.CustomerInfo.Email, order.CustomerInfo.IdCard, order.CustomerInfo.Gender,
            order.CustomerInfo.BirthDate.ToString(), order.CustomerInfo.Nationality, order.CustomerInfo.Province, order.CustomerInfo.Occupation, order.CustomerInfo.StreetName, order.CustomerInfo.StreetType);
            }



            var orderData = new OrderHeaderCreationData.OrderData(order.MarketplaceOrderId, OrderStatusEnum.Processed, order.CountryURI, order.QuantityOrdered, order.PricingId, order.YearKms, order.TermInMonths, order.MonthFee, order.Price, order.InsuranceMonthFee, order.AnnualMileageUnit, order.Id);

            List<OrderPartnerCustomAttributesSQL> customAttibutesAll = null;
            if (order.CustomAttributes?.Any() ?? false)
            {
                customAttibutesAll = new List<OrderPartnerCustomAttributesSQL>();
                order.CustomAttributes.ForEach(p => customAttibutesAll.Add(new OrderPartnerCustomAttributesSQL(p.Key, p.Value)));
            }

            OrderHeaderCreationData.OrderHeaderData orderHeaderData = new OrderHeaderCreationData.OrderHeaderData(order.MarketplaceOrderId, OrderStatusEnum.Processed, order.PurchaseDate, order.LastUpdateDate, customerSQL, orderData, customAttibutesAll);

            return new OrderHeaderCreationData(orderHeaderData, order.MarketplaceId, order.CampaignId, order.CountrySource, order.Owner, order.ReservationId, order.CustomerInfo?.BusinessName);

        }
        /// <summary>
        /// Create base order
        /// </summary>
        /// <param name="partnerOrder"></param>
        /// <param name="marketplaceIdParam"></param>
        /// <param name="warningCampaignToOrderAsignation"></param>
        /// <param name="result"></param>
        private void CreateBaseOrder(PartnerOrderCreationCommand partnerOrder, out Dictionary<string, string> warningCampaignToOrderAsignation, out ProcessOrderResults result)
        {
            if (partnerOrder == null)
            {
                throw new ArgumentNullException(nameof(partnerOrder));
            }
            if (string.IsNullOrWhiteSpace(partnerOrder.MarketplaceId))
            {
                throw new ArgumentNullException(nameof(partnerOrder.MarketplaceId));
            }
            string stockWarning;
            try
            {
                var orderHeaderCreationData = MapOrderFromPartnerOrder(partnerOrder);
                result = _stockRepository.ProcessExternalOrder(orderHeaderCreationData, out warningCampaignToOrderAsignation, out stockWarning);
            }
            catch (Exception ex) when (ex is InitialStockException ||
                             ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(partnerOrder?.Id.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {partnerOrder?.Id}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (ReservationConflictException)
            {
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.Error, errorDescription: "Error creating partner order. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            if (!string.IsNullOrWhiteSpace(stockWarning))
            {
                WriteLogHelper($"Update stock warning: {stockWarning}", LogCodes.StockControl, result.Order?.AmazonItemOrderId);
            }
            if (!result.Result)
            {
                WriteLogHelper($"There is an error processing the order item {result.Order?.AmazonItemOrderId}: {result.ErrorDescripcion}", LogCodes.StockControl, result.Order?.AmazonItemOrderId);
            }

            try
            {
                SendSBMessage(result, OrderActions.OrderComplete).GetAwaiter().GetResult();
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.Warning, errorDescription: "Error sending sb message", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
			try
			{
				ProcessReminders(partnerOrder, result).GetAwaiter().GetResult();
			}
            catch (ArgumentException ex)
            {
                _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.Warning, errorDescription: $"Error processing next notification order {partnerOrder?.Id} - {partnerOrder?.MarketplaceId} - {partnerOrder?.CountrySource}", receivedjson: JsonConvert.SerializeObject(partnerOrder), exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }
            catch (Exception ex)
			{
				_plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.Warning, errorDescription: $"Error processing next notification order {partnerOrder?.Id} - {partnerOrder?.MarketplaceId} - {partnerOrder?.CountrySource}", receivedjson: JsonConvert.SerializeObject(partnerOrder), exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
            foreach (var errorString in warningCampaignToOrderAsignation)
            {
                if (!string.IsNullOrEmpty(errorString.Value))
                {
                    WriteLogHelper(errorString.Value, LogCodes.OrderReceivedFromMk, errorString.Key);
                }
            }
        }
        /// <summary>
        /// Process current message and send the next one if applicable
        /// </summary>
        /// <param name="partnerOrder"></param>
        /// <param name="result"></param>
        internal async protected virtual Task ProcessReminders(PartnerOrderCreationCommand partnerOrder, ProcessOrderResults result)
        {
            var send = false;
            try
            {
                send = MarketplaceEnum.New(partnerOrder.MarketplaceId).SendReminderMessage;
            }
            catch (ArgumentException ex)
            {
                _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.Warning, errorDescription: $"Error sending Reminder message. {partnerOrder?.Id} - {partnerOrder?.MarketplaceId} - {partnerOrder?.CountrySource}", receivedjson: JsonConvert.SerializeObject(partnerOrder), exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            }

            if (send)
            {
                (NotificationTypeEnum? notificationType, TimeSpan? delay) = ReminderTypeFactory.NextReminderType(partnerOrder.PurchaseDate, OrderStatusEnum.New(partnerOrder.OrderStatus), partnerOrder.MarketplaceId, null);
                if (delay.HasValue)
                {
                    OrderReminderEvent nextOrderReminder = null;
                    nextOrderReminder = new OrderReminderEvent(result.Order.Id, partnerOrder.Id, partnerOrder.PurchaseDate, partnerOrder.MarketplaceId, partnerOrder.CountrySource);

                    var queueResult = await _queue.SendMessageAsync(
                                System.Text.Json.JsonSerializer.Serialize(nextOrderReminder, _jsonOptions), delay.Value);

                    _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.OrderReminderSent, errorDescription: $"Error processing next notification order {partnerOrder?.Id} - {partnerOrder?.MarketplaceId} - {partnerOrder?.CountrySource} - Message:{queueResult?.Value?.MessageId} with delay {delay?.TotalMinutes}", receivedjson: JsonConvert.SerializeObject(nextOrderReminder));
                }
            }
        }

        /// <summary>
        /// Fill response after order creation
        /// Test if the partner needs to await for validation
        /// Wait for validation (test against Omega)
        /// </summary>
        /// <param name="partnerOrder"></param>
        /// <param name="result"></param>
        /// <returns></returns>
        internal protected virtual async Task<PartnerOrderResponseModel> FillResponseAfterCreationAsync(PartnerOrderCreationCommand partnerOrder, ProcessOrderResults result)
        {
            if(partnerOrder==null)
            {
                throw new ArgumentNullException(nameof(partnerOrder));
            }
            if(result?.Order==null)
            {
                throw new ArgumentNullException(nameof(result));
            }
            var response = new PartnerOrderResponseModel()
            {
                OperationId = result.Order.OmegaId,
                Url = result.Order.CountryURI,
                FinalStock = result.FinalStock
            };
            var ownerCountryCode = result.Order?.OrderHeader?.CountryDelegation?.Owner?.CountryCode;
            if(string.IsNullOrWhiteSpace(ownerCountryCode))
            {
                _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.Error, errorDescription: $"The order {result.Order?.AmazonItemOrderId} without owner country code to wait for validation");
                return response;
            }
            //After sending the SB message we need to wait for the order validation
            var validationResult = await WaitForValidationAsync(string.Empty, partnerOrder.MarketplaceId, result.Order.OmegaId, result.Order.OrderHeader.CountryDelegation.Owner.CountryCode, _serviceSettings.WaitForValidation);
            var validation = validationResult.Item1;
            var newUrl = validationResult.Item2;
			if (validation)
            {
                if (!string.IsNullOrWhiteSpace(newUrl))
                {
                    response.Url = newUrl;
                }
                else
                {
                    _plasmaLogger.WriteLog(partnerOrder.Id, LogCodes.OrdersReceived, errorDescription: $"The order {result.Order?.AmazonItemOrderId} hasn't been validated but it was created");
                    response.Url = null;          

                }
            }            

            return response;
        }

        private const int maxTries = 15;
        private const int miliseconds = 1000;        

        /// <summary>
        /// If marketplaceId is LDA
        /// </summary>
        /// <param name="newUrl"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="omegaId"></param>
        /// <param name="locale"></param>
        /// <param name="waitForValidation">From settings explicitly wait or not</param>
        /// <returns>true is a newUrl is trying to be gotten</returns>
        internal protected virtual async Task<(bool,string)> WaitForValidationAsync(string newUrl, string marketplaceId, string omegaId, string locale, bool waitForValidation)
        {
            int counter = 0;
            OrderValidationResult result = null;
            newUrl = string.Empty;
            //Not required to get a url
            if (!waitForValidation)
                return (false, newUrl);
            //Not required for this marketplaceId
            var task = await AwaitPartnerValidation(marketplaceId);
            if (!task)
                return (false, newUrl);

            while (counter < maxTries)
            {
                Thread.Sleep(miliseconds);
                counter++;
                try
                {
                    result = _orderRepository.GetValidationResult(omegaId, locale).GetAwaiter().GetResult();
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(omegaId, LogCodes.Error, errorDescription: "Error getting validation result. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    //Next time
                }
                if (!string.IsNullOrWhiteSpace(result?.ContractProcessUrl))
                {
                    newUrl = result.ContractProcessUrl;
                    _plasmaLogger.WriteLog(omegaId, LogCodes.OrderValidatedbyCountry, errorDescription: $"Attempt {counter} to make sure the order is validated. Url gotten {result.ContractProcessUrl}");
                    return (true, newUrl);
                }
                else
                {
                    _plasmaLogger.WriteLog(omegaId, LogCodes.OrderValidatedbyCountry, errorDescription: $"Attempt {counter} to make sure the order is validated but not");
                }
            }
            //We tried it but the url couldn't be gotten - always true if we tried
            return (true, newUrl);
        }

        /// <summary>
        /// Check the partner needs wait for the validation
        /// </summary>
        /// <param name="code"></param>
        /// <returns></returns>
        internal protected virtual async Task<bool> AwaitPartnerValidation(string code)
        {
            var client = _httpClientFactory.CreateClient("OmegaPartnerAPI");
            var uri = _serviceSettings.uriPartner + "Partners/" + code;
            var response = await client.GetAsync(uri);
            if (!response.IsSuccessStatusCode)
            {
                _plasmaLogger.WriteLog(code, LogCodes.Warning, errorDescription: $"{uri} to get partner returns {response?.StatusCode}");
                return false;
            }

            var partner = await FromResultToJson<PartnerModel>(response);
            return partner.WaitForValidation;
        }

		private async Task<T> FromResultToJson<T>(HttpResponseMessage response)
		{
            if (response != null && response.IsSuccessStatusCode)
            {
                var receiveStream = await response.Content.ReadAsStreamAsync();
                var readStream = new StreamReader(receiveStream, Encoding.UTF8);
                var text = readStream.ReadToEnd();
                return JsonConvert.DeserializeObject<T>(text);
            }
            return default(T);
        }

        /// <summary>
        /// Create a new order from mock
        /// </summary>
        /// <param name="mockOrder"></param>
        /// <param name="marketplaceIdParam"></param>
        /// <param name="warningCampaignToOrderAsignation"></param>
        /// <returns></returns>
        public PartnerOrderResponseModel CreateMockOrder(PartnerOrderCreationCommand mockOrder, out Dictionary<string, string> warningCampaignToOrderAsignation)
        {
            CreateBaseOrder(mockOrder, out warningCampaignToOrderAsignation, out ProcessOrderResults result);
            return new PartnerOrderResponseModel()
            {
                OperationId = result.Order.OmegaId,
                Url = result.Order.CountryURI,
                FinalStock = result.FinalStock
            };
        }
        /// <summary>
        /// Send SB message with the result
        /// </summary>
        /// <param name="result"></param>
        /// <param name="orderAction"></param>
        /// <returns></returns>
        internal protected virtual async Task<bool> SendSBMessage(ProcessOrderResults result, OrderActions orderAction)
        {

            OrderInfoSB orderSBInfo = null;
            try
            {
                orderSBInfo = _orderRepository.GetOrderInfoById(result.Order.Id.ToString());
                if (orderSBInfo==null || string.IsNullOrWhiteSpace(orderSBInfo.CountryCode))
                {
                    throw new Exception($"Order not found {result?.Order?.Id} - CountryCode {orderSBInfo?.CountryCode}");
                }
            }
            catch (Exception ex)
            {
                WriteLogHelper($"Error: Getting OrderId {result.Order.Id} to send SB message", LogCodes.Error, "", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            var subscriptionFilter = orderSBInfo.OwnerSubscriptionFilter;

            List<ProcessOrderResults> results = new List<ProcessOrderResults>()
                {
                    result
                };
            List<ProcessBusBase> busOrders = new List<ProcessBusBase>()
                {
                    new ProcessBusBase()
                    {
                        Locale = subscriptionFilter,
                        BusEntity = FillOrderMessageByOrderSql(orderAction, orderSBInfo)
                    }
                };
            
            Dictionary<string, Response> responses = await SendProcessBusBase(busOrders, results);
            if (responses?.Count > 0)
            {
                foreach (var responseAux in responses)
                {
                    try
                    {
                        var serviceBusMessageData = new ServiceBusMessageData(result.Order.OrderHeader.CountryDelegation.Id,
                            EntityTypeEnum.Order,
                            responseAux.Key,
                            responseAux.Value.messageId,
                            responseAux.Value.messageBody,
                            DateTime.Now.ToUniversalTime());
                        
                        await _serviceBusMessageRepository.AddNewServiceBusMessageDataAsync(serviceBusMessageData);
                    }
                    catch (Exception ex)
                    {
                        WriteLogHelper($"Error: Saving SB message in SQL. OrderId {responseAux.Key}", LogCodes.Error, busOrders?.FirstOrDefault()?.Locale, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                    }
                }
            }
            return true;
        }

        /// <summary>
        /// Send Process Bus Base 
        /// </summary>
        /// <param name="busOrders"></param>
        /// <param name="results"></param>
        /// <returns></returns>
        internal protected virtual async Task<Dictionary<string, Response>> SendProcessBusBase(List<ProcessBusBase> busOrders, List<ProcessOrderResults> results)
        {
            Dictionary<string, Response> responses = null;           
            //Send service bus messages
            if (busOrders?.Count > 0)
            {
                responses = new Dictionary<string, Response>();
                foreach (var bo in busOrders)
                {
                    OrderMessage busOrder = (bo?.BusEntity as OrderMessage);
                    if (busOrder != null)
                    {
                        var response = await ProcessBusOrderMessage(busOrder, bo.Locale,results);
                        if (response != null)
                        {
                            responses.Add(busOrder.OrderId, response);
                        }
                    }
                    else
                    {
                        WriteLogHelper($"Error Send Order to service bus. SendProcessBusBase {bo.BusEntity.GetType().Name}", LogCodes.Error, bo.Locale);
                    }
                }
            }
            return responses?.Count() > 0 ? responses : null;
        }
        /// <summary>
        /// Process Bus Order Message
        /// </summary>
        /// <param name="busOrder"></param>
        /// <param name="locale"></param>
        /// <param name="results"></param>
        /// <returns></returns>
        internal protected async Task<Response> ProcessBusOrderMessage(OrderMessage busOrder, string locale, List<ProcessOrderResults> results)
        {
            Response response = null;
            bool correcto = false;
            bool sendMessage = true;

            if (results?.Any() ?? false)
            {
                var resultsForTheOrder = results.Where(p => (p.Order?.AmazonItemOrderId == busOrder.MarketplaceOrderItemId || p.Order?.AmazonItemOrderId == busOrder.MarketplaceOrderId)).ToList();

                //Set error detail if proceed, result false
                var resultToNotify = resultsForTheOrder.Where(p=>!p.Result).FirstOrDefault();
                if (resultToNotify != null)
                {
                    busOrder.ErrorDetail = resultToNotify.ErrorDescripcion;
                }
                //Get order sql from the results
                var order = resultsForTheOrder.Select(x => x.Order).FirstOrDefault();

                if (order==null || order?.OrderStatus == OrderStatusEnum.ReadingCustomizedInfo.Code)
                {
                    //Dont sent the message to service bus due to we have to read customized info.
                    sendMessage = false;
                }
            }

            if (sendMessage)
            {
                try
                {
                    response = await SendRealMessage(busOrder, locale); 
                    correcto = response.result;
                    if (correcto)
                    {
                        WriteLogHelper($"Order sent to service bus. ORDER DETAIL. Locale {locale} Mk orderId {busOrder?.MarketplaceOrderId}", LogCodes.OrderSentToCountry, locale);
                    }
                }
                catch (Exception ex)
                {
                    WriteLogHelper($"Error Send Order to service bus. ReadOrderItemsFunction. Locale {locale} Mk orderId {busOrder?.MarketplaceOrderId}", LogCodes.Error, locale, CustomJsonConvert.SerializeObject(ex));

                }
            }
            return response;
        }
        /// <summary>
        /// Send real message
        /// </summary>
        /// <param name="busOrder"></param>
        /// <param name="locale"></param>
        /// <returns></returns>
        internal protected virtual async Task<Response> SendRealMessage(OrderMessage busOrder,string locale)
        {
            if(_serviceSettings.SendServiceBusMessage)
              return await serviceBusGeneric.SendGenericMessageAsync(locale, busOrder);

            return await Task.FromResult(new Response() { result = true, messageBody = JsonConvert.SerializeObject(busOrder), messageId = locale+"_"+Guid.NewGuid().ToString() });
        }        

        /// <summary>
        /// Logger
        /// </summary>
        /// <param name="message"></param>
        /// <param name="logCodes"></param>
        /// <param name="campaginId"></param>
        /// <param name="exceptionMessage"></param>
        internal protected virtual void WriteLogHelper(string message, LogCodes logCodes, string campaginId, string exceptionMessage = "")
        {
            _plasmaLogger.WriteLog(campaginId, logCodes, "", errorDescription: message, exceptionMessage: exceptionMessage);
        }

        /// <summary>
        /// Validations for Partner orders
        /// </summary>
        /// <param name="marketplaceId"></param>
        /// <param name="partnerOrder"></param>
        /// <param name="errorDescription"></param>
        /// <returns></returns>
        public bool ValidateLDAOrder(string marketplaceId, PartnerOrderModel partnerOrder, out Dictionary<string, List<string>> errorDescription)
        {
            if (partnerOrder is null)
            {
                throw new ArgumentNullException(nameof(partnerOrder));
            }

            errorDescription = new Dictionary<string, List<string>>();

            ValidatePartnerCustomerInfoRequiredFields(marketplaceId,partnerOrder.CustomerInfo, out errorDescription);

            return !errorDescription.Any();
        }

        /// <summary>
        /// Validate required fields in CustomerInfo for Partners
        /// </summary>
        /// <param name="marketplaceId"></param>
        /// <param name="customerInfo"></param>
        /// <param name="errorDescription"></param>
        internal protected virtual void ValidatePartnerCustomerInfoRequiredFields(string marketplaceId, PartnerCustomerInformationModel customerInfo, out Dictionary<string, List<string>> errorDescription)
        {
            errorDescription = new Dictionary<string, List<string>>();
            //This aux dictionary to only return error description with data if applicable
            var errors = new Dictionary<string, List<string>>();
            errors.Add($"{nameof(customerInfo)}", new List<string>());
            if (customerInfo == null)
            {
                errors[$"{nameof(customerInfo)}"].Add("Value can't be null");
            }
            else
            {
                //Minimum information - email
                if (string.IsNullOrWhiteSpace(customerInfo.Email)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.Email)}': Value can't be null or empty");
                //In LDA all the information is required
                if (marketplaceId == MarketplaceEnum.LDA.MarketplaceId)
                {
                    if (string.IsNullOrWhiteSpace(customerInfo.Province)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.Province)}': Value can't be null or empty");
                    if (string.IsNullOrWhiteSpace(customerInfo.StateOrRegion)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.StateOrRegion)}': Value can't be null or empty");
                    if (string.IsNullOrWhiteSpace(customerInfo.City)) errors[$"{nameof(customerInfo)}"].Add($"{nameof(customerInfo.City)}: Value can't be null or empty");
                    if (string.IsNullOrWhiteSpace(customerInfo.PostalCode)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.PostalCode)}': Value can't be null or empty");
                    if (string.IsNullOrWhiteSpace(customerInfo.Nationality)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.Nationality)}': Value can't be null or empty");
                    if (string.IsNullOrWhiteSpace(customerInfo.StreetType)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.StreetType)}': Value can't be null or empty");
                    if (string.IsNullOrWhiteSpace(customerInfo.StreetName)) errors[$"{nameof(customerInfo)}"].Add($"'{nameof(customerInfo.StreetName)}': Value can't be null or empty");
                }
            }

            if (errors[$"{nameof(customerInfo)}"].Any())
            {
                errorDescription.Add($"{nameof(customerInfo)}", errors[$"{nameof(customerInfo)}"]);
            }
        }
    }
}


Tengo estos tests:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;


using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using FluentAssertions;
using Infrastructure;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Partner.Models.Order;
using Plasma2API.Services.Tests.Factories;
using RepositorySQLServer.Repositories.Interfaces;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Net.Http;
using System.Threading.Tasks;
using Xunit;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Application.PartnerOrder;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase;
using Ald.Omega.Dispatcher.ServiceBus.Interfaces;
using Ald.Omega.Dispatcher.Application;
using System.Linq;
using Omega.Business.Models.Order;
using Infrastructure.Exceptions;
using Omega.Business.Enums;
using Azure.Storage.Queues;
using System.Linq.Expressions;

namespace Plasma2API.Services.Tests
{

    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class PartnerOrderServiceTest_L0
    {
        /// <param name="stockRepository"></param>
        /// <param name="orderRepository"></param>
        /// <param name="mapper"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="campaignRepository"></param>
        /// <param name="marketplaceDelegationRepository"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="ownerRepository"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="httpClientFactory"></param>

        Mock<IStockRepository> stockRepository;
        Mock<IOrderRepository> orderRepository;
        Mock<IMapper> mapper;
        Mock<IPlasmaLogger> plasmaLogger;
        Mock<RepositorySQLServer.Repositories.ICampaignRepository> campaignRepository;
        Mock<IMarketplaceDelegationRepository> marketplaceDelegationRepository;
        Mock<IServiceBusMessageRepository> serviceBusMessageRepository;
        Mock<IOwnerRepository> ownerRepository;
        IOptions<Infrastructure.ServiceSettings> serviceSettings;
        Mock<IHttpClientFactory> httpClientFactory;
        Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> topicSender;

        public PartnerOrderServiceTest_L0()
        {
            serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>();
            stockRepository = new Mock<IStockRepository>();
            orderRepository = new Mock<IOrderRepository>();
            campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            marketplaceDelegationRepository = new Mock<IMarketplaceDelegationRepository>();
            ownerRepository = new Mock<IOwnerRepository>();
            serviceSettings = Options.Create(LwAProfileServiceFactory.FillServiceSettings());
            httpClientFactory = new Mock<IHttpClientFactory>();
            mapper = new Mock<IMapper>();
            plasmaLogger = new Mock<IPlasmaLogger>();
            topicSender = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>();
            plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));           
        }
        [Fact]
        public async Task CreatePartnerOrder_WithBadParameters_ShouldReturnArgumentException()
        {
            Dictionary<string, string> dict = null;
            //Arrage
            var service = CreateDefaultServiceBase(mockService:true);

			//Act
			Func<Task> result = async () => await service.Object.CreatePartnerOrderAsync(null, dict);
            //Assert
            await result.Should().ThrowAsync<ArgumentNullException>("partnerOrder required");

            //Arrage
            service = CreateDefaultServiceBase();
            var data = FillPartnerOrderCreationCommand();
            data.MarketplaceId = null;
			//Act
			result = async () => await service.Object.CreatePartnerOrderAsync(data, dict);
            //Assert
            await result.Should().ThrowAsync<ArgumentNullException>("marketplaceIdParam required");
        }
        
        [Fact]
        public async Task CreatePartnerOrder_WithCorrectData_ShouldReturnAResponse()
        {            
            //Arrange
            Dictionary<string, string> dict = new Dictionary<string, string>();
            var service = CreateDefaultServiceMockSecondary();
            var result = await service.Object.CreatePartnerOrderAsync(FillPartnerOrderCreationCommand(), dict);
            //Assert
            result.Item1.Should().BeEquivalentTo(FillPartnerOrderResponseModel());
        }
        [Fact]
        public void CreatePartnerOrder_WithMappignNull_ShouldReturnException()
        {
            //ddd_review test RGL

            ////Arrange
            //Dictionary<string, string> dict = new Dictionary<string, string>();
            //var service = CreateDefaultServiceMockSecondary();
            //service.Setup(p => p.MapOrder(It.IsAny<PartnerOrderModel>())).Returns((OrderHeaderSQL)null);
            //Action act = () => service.Object.CreatePartnerOrder(FillPartnerOrderCreationCommand(), "LDA", out dict);
            ////Assert
            //act.Should().Throw<Exception>();
            //service.Verify(p => p.MapOrder(It.IsAny<PartnerOrderModel>()));
            
        }
        [Fact]
        public async Task CreatePartnerOrder_WithSecundaryMethodWithException_ShouldReturnException()
        {
            //ddd_review test RGL

            Dictionary<string, string> dict2 = null;
            string stockW = null;
            //Arrange
            var stockRepositoryParam = new Mock<IStockRepository>();
            stockRepositoryParam.Setup(p => p.ProcessExternalOrder(It.IsAny<OrderHeaderCreationData>(),out dict2,
              out stockW)).Throws<Exception>().Verifiable();
            Dictionary<string, string> dict = new Dictionary<string, string>();
            var service = CreateDefaultServiceMockSecondary(stockRepositoryParam: stockRepositoryParam);
			Func<Task> result = async () => await service.Object.CreatePartnerOrderAsync(FillPartnerOrderCreationCommand(),  dict);
            //Assert
            await result.Should().ThrowAsync<Exception>();
            stockRepositoryParam.VerifyAll();


            //Arrange
            dict = new Dictionary<string, string>();
            service = CreateDefaultServiceMockSecondary();
            service.Setup(p => p.SendSBMessage(It.IsAny<ProcessOrderResults>(), It.IsAny<OrderActions>())).Throws<Exception>();
			//Act
			result = async () => await service.Object.CreatePartnerOrderAsync(FillPartnerOrderCreationCommand(), dict);
            //Assert
            await result.Should().NotThrowAsync<Exception>();
            service.Verify(p => p.SendSBMessage(It.IsAny<ProcessOrderResults>(), It.IsAny<OrderActions>()));


            //Arrange
            dict = new Dictionary<string, string>();
            service = CreateDefaultServiceMockSecondary();
            service.Setup(p => p.FillResponseAfterCreationAsync(It.IsAny<PartnerOrderCreationCommand>(), It.IsAny<ProcessOrderResults>())).Throws<Exception>();
			//Act
			result = async () => await service.Object.CreatePartnerOrderAsync(FillPartnerOrderCreationCommand(), dict);
            //Assert
            await result.Should().ThrowAsync<Exception>();
            service.Verify(p => p.FillResponseAfterCreationAsync(It.IsAny<PartnerOrderCreationCommand>(), It.IsAny<ProcessOrderResults>()));
        }       
        [Fact]
        public async Task SendSBMessage_WhenGetOrderInfoByIdNotExists_ShouldThrowException()
        {
            //Arrange
            Mock<IOrderRepository> orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderInfoById(It.IsAny<string>(), It.IsAny<IdType>())).Returns((OrderInfoSB)null).Verifiable(); 
            var service = CreateDefaultServiceBase(orderRepositoryParam: orderRepo);
            //Act
            Func<Task> act = async () => await service.Object.SendSBMessage(FillProcessOrderResults(), OrderActions.NewOrder);
            //Assert
            await act.Should().ThrowAsync<Exception>();
            orderRepo.VerifyAll();

            //Arrange
            orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderInfoById(It.IsAny<string>(), It.IsAny<IdType>())).Throws<Exception>().Verifiable();
            service = CreateDefaultServiceBase(orderRepositoryParam: orderRepo, mockService: false);
            //Act
            act = async () => await service.Object.SendSBMessage(FillProcessOrderResults(), OrderActions.NewOrder);
            //Assert
            await act.Should().ThrowAsync<Exception>();
            orderRepo.VerifyAll();


            //Arrange
            orderRepo = new Mock<IOrderRepository>();
            orderRepo.Setup(p => p.GetOrderInfoById(It.IsAny<string>(), It.IsAny<IdType>())).Returns(new OrderInfoSB()
            {
                CountryCode=""
            }).Verifiable();
            service = CreateDefaultServiceBase(orderRepositoryParam: orderRepo);
            //Act
            act = async () => await service.Object.SendSBMessage(FillProcessOrderResults(), OrderActions.NewOrder);
            //Assert
            await act.Should().ThrowAsync<Exception>();
            orderRepo.VerifyAll();
        }

        [Fact]
        public async Task SendProcessBusBase_WhenBusOrdersNull_ShouldReturnNull()
        {
            //Arrange
            var service = CreateDefaultServiceBase(mockService: false);
            //Act
            var result = await service.Object.SendProcessBusBase(null, null);
            //Assert
            result.Should().BeNull();
        }
        [Fact]
        public async Task SendProcessBusBase_WhenBusOrdersIsNotOrderMessageNull_ShouldReturnNull()
        {
            //Arrange
            var service = CreateDefaultServiceBase(mockService:false);
            var a = new List<ProcessBusBase>
            {
                new ProcessBusBase()
                {
                    BusEntity = new CampaignMessage(),
                    Locale = "ES"
                }
            };
            //Act
            var result = await service.Object.SendProcessBusBase(a, null);
            //Assert
            result.Should().BeNull();
            service.Verify(p => p.WriteLogHelper(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>()), Times.AtLeastOnce, "Write Log");
        }
        [Fact]
        public async Task SendProcessBusBase_WhenOrderWithNoResult_ShouldReturnNull()
        {
            //Arrange
            var service = CreateDefaultServiceBase(mockService: false);
            var orderMessage = OrderServiceObjectsFactory.FillOrderMessage(orderId:"456");
            
            var a = new List<ProcessBusBase>
            {
                new ProcessBusBase()
                {
                    BusEntity = orderMessage,
                    Locale = "ES"
                }
            };
            var processOrderResults = new List<ProcessOrderResults>
            {
                new ProcessOrderResults(new OrderSQL()
                    {
                        AmazonItemOrderId = "123"
                    },true,"",0)
            };
            //Act
            var result = await service.Object.SendProcessBusBase(a, processOrderResults);
            //Assert
            result.Should().BeNull();
        }
        [Fact]
        public async Task SendProcessBusBase_WhenOrderWithResult_ShouldReturnResponseAsync()
        {
            //Arrange
            var service = CreateDefaultServiceBase(mockService: false);
            var orderMessage = OrderServiceObjectsFactory.FillOrderMessage(orderId: "123");
			service.Setup(p => p.SendRealMessage(It.IsAny<OrderMessage>(), It.IsAny<string>())).ReturnsAsync(new Response()).Verifiable();
			var a = new List<ProcessBusBase>
            {
                new ProcessBusBase()
                {
                    BusEntity = orderMessage,
                    Locale = "ES"
                }
            };
            var processOrderResults = new List<ProcessOrderResults>
            {
                new ProcessOrderResults(new OrderSQL()
                    {
                        AmazonItemOrderId = "123",
                        OrderStatus = OrderStatusEnum.Validated.Code
                    },true,"",0)
            };
            //Act
            var result = await service.Object.SendProcessBusBase(a, processOrderResults);
            //Assert
            result.Should().NotBeNull();
            result.Should().HaveCount(1);
            service.Verify(p => p.SendRealMessage(It.IsAny<OrderMessage>(),
				It.IsAny<string>()), Times.AtLeastOnce, "Send message");

            //Arrange - In reading CustomizedInfo not send message
            service = CreateDefaultServiceBase(mockService: false);            
            processOrderResults = new List<ProcessOrderResults>
            {
                new ProcessOrderResults(new OrderSQL()
                    {
                        AmazonItemOrderId = "123",
                        OrderStatus = OrderStatusEnum.ReadingCustomizedInfo.Code
                    },true,"",0)
            };
            //Act
            result = await service.Object.SendProcessBusBase(a, processOrderResults);
            //Assert
            result.Should().BeNull();
            service.Verify(p => p.SendRealMessage(It.IsAny<OrderMessage>(),
                It.IsAny<string>()), Times.Never, "No send message");
        }
        [Fact]
        public async Task FillResponseAfterCreation_WhenWaitForValidationIsFalse_ShouldReturnResponseWithTheResultInformation()
        {
            string newUrl = string.Empty;
            //Arrange
            var service = CreateDefaultServiceBase(mockService: false);
            var tuple = (false, newUrl);
            service.Setup(p => p.WaitForValidationAsync(newUrl, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(tuple);

            var processOrderResults = new ProcessOrderResults(new OrderSQL()
            {
                OmegaId="123",
                CountryURI="www.countryURI.es"
            }, true, "", 5);

            //Act
            var result = await service.Object.FillResponseAfterCreationAsync(FillPartnerOrderCreationCommand(), processOrderResults);
            //Assert
            result.Url.Should().Be(processOrderResults.Order.CountryURI);
            result.OperationId.Should().Be(processOrderResults.Order.OmegaId);
            result.FinalStock.Should().Be(processOrderResults.FinalStock);
        }
        [Fact]
        public async Task FillResponseAfterCreation_WhenWaitForValidationIsTrue_ShouldReturnResponseWithUrlFromValidation()
        {
            string newUrl = "www.otherURI.es";
            //Arrange
            var service = CreateDefaultServiceBase(mockService: false);
            var tuple = (true, newUrl);
            service.Setup(p => p.WaitForValidationAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(tuple);

            var processOrderResults = new ProcessOrderResults(new OrderSQL()
            {
                OmegaId = "123",
                CountryURI = "www.otherURI.es",
                OrderHeader = new OrderHeaderSQL()
                {
                    CountryDelegation =  new CountryDelegationSQL(new OwnerSQL()
                        {
                            CountryCode = "ES"
                        }, new MarketplaceDelegationSQL("ALDFLEX", "http://www.url.es", "ALDFLEX", "-")
                        {
                            Id = 5,
                            CarMarketplace = new CarMarketplaceSQL("Amz", "Amz")
                        })
                }
            }, true, "", 5);

            //Act
            var result = await service.Object.FillResponseAfterCreationAsync(FillPartnerOrderCreationCommand(), processOrderResults);
            //Assert
            result.Url.Should().Be(newUrl);
            result.OperationId.Should().Be(processOrderResults.Order.OmegaId);
            result.FinalStock.Should().Be(processOrderResults.FinalStock);



            //Arrange - With no url, write log and assign null to the Url
            newUrl = null;
            tuple = (true, newUrl);
            service = CreateDefaultServiceBase(mockService: false);
            service.Setup(p => p.WaitForValidationAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(tuple);
            //Act
            result = await service.Object.FillResponseAfterCreationAsync(FillPartnerOrderCreationCommand(), processOrderResults);
            //Assert
            result.Url.Should().BeNull();
            plasmaLogger.Verify(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.AtLeastOnce, "The url was empty after waiting for the validation");
        }
        [Fact]
        public async Task WaitForValidation_WhenAwaitPartnerValidationIsFalse_ShouldReturnFalse()
        {
            bool settings = true;
            //Arrange
            string newUrl = string.Empty;
            var service = CreateDefaultServiceBase(mockService: false);
            service.Setup(p => p.AwaitPartnerValidation(It.IsAny<string>())).ReturnsAsync(false);
            //Act
            var result = await service.Object.WaitForValidationAsync(newUrl,"","","", settings);
            //Assert
            result.Item1.Should().BeFalse("The partner says no");
        }
        [Fact]
        public async Task WaitForValidation_WhenSettingWaitIsFalse_ShouldReturnFalse()
        {
            bool settings = false;
            //Arrange
            string newUrl = string.Empty;
            var service = CreateDefaultServiceBase(mockService: false);
            //Act
            var result = await service.Object.WaitForValidationAsync(newUrl, "", "", "", settings);
            //Assert
            result.Item1.Should().BeFalse("Settings false");
        }
        [Fact]
        public async Task WaitForValidation_WhenGetValidationResultWithUrl_ShouldHaveNewUrl()
        {
            bool settings = true;
            //Arrange
            string newUrl = string.Empty;
            Mock<IOrderRepository> orderRepositoryAux = new Mock<IOrderRepository>();
            orderRepositoryAux.Setup(p => p.GetValidationResult(It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new OrderValidationResult()
            {
                ContractProcessUrl = "www.newurl.es",
                Status = "Validated"
            });
            var service = CreateDefaultServiceBase(orderRepositoryParam: orderRepositoryAux, mockService: false);
            service.Setup(p => p.AwaitPartnerValidation(It.IsAny<string>())).ReturnsAsync(true);

            //Act
            var result = await service.Object.WaitForValidationAsync(newUrl, "", "", "", settings);

            //Assert
            result.Item1.Should().BeTrue("We tried and we've got the url");
			result.Item2.Should().Be("www.newurl.es");


            //Arrange - OrderValidationResult with ContractProcessUrl empty
            newUrl = "-";
            orderRepositoryAux = new Mock<IOrderRepository>();
            orderRepositoryAux.Setup(p => p.GetValidationResult(It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new OrderValidationResult()
            {
                ContractProcessUrl = "",
                Status = "Validated"
            });
            service = CreateDefaultServiceBase(orderRepositoryParam: orderRepositoryAux, mockService: false);
            service.Setup(p => p.AwaitPartnerValidation(It.IsAny<string>())).ReturnsAsync(true);

            //Act
            result = await service.Object.WaitForValidationAsync(newUrl, "", "", "", settings);

			//Assert
			result.Item1.Should().BeTrue("We tried but we cant");
			result.Item2.Should().BeEmpty("The result was empty");



            //Arrange - GetValidationResult with Exception
            newUrl = "-";
            orderRepositoryAux = new Mock<IOrderRepository>();
            orderRepositoryAux.Setup(p => p.GetValidationResult(It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();
            service = CreateDefaultServiceBase(orderRepositoryParam: orderRepositoryAux, mockService: false);
            service.Setup(p => p.AwaitPartnerValidation(It.IsAny<string>())).ReturnsAsync(true);
            //Act
            result = await service.Object.WaitForValidationAsync(newUrl, "", "", "", settings);
			//Assert
			result.Item1.Should().BeTrue("We tried but we cant");
			result.Item2.Should().BeNullOrEmpty("The result returns an exception");
        }
        
        [Fact]
        public void ProcessCustomAttributesCustomerSQL_WhenOrderWithCustomAttibutes_ShouldAssignAddressTypeIdItsFound()
        {
            string fulfilmentType = "C";
            //Arrange
            var service = CreateDefaultServiceBase();
            var customAttributes = new List<OrderPartnerCustomAttributesSQL>()
            {
                new OrderPartnerCustomAttributesSQL("FulfilmentType",fulfilmentType)
            };
            OrderSQL orderSQL = new OrderSQL();
            orderSQL.SetOrderHeader(new OrderHeaderSQL()
            {
                CustomerInformation = new CustomerSQL()
            });
            //Act
            orderSQL.ProcessCustomAttributes(customAttributes, "");
            var customer = orderSQL.OrderHeader.CustomerInformation;
            //Assert
            customer.AddressType.Should().Be(fulfilmentType);


            //Arrange
            orderSQL = new OrderSQL();
            orderSQL.SetOrderHeader(new OrderHeaderSQL()
            {
                CustomerInformation = new CustomerSQL()
            });
            customAttributes = null;
            //Act
            customer = orderSQL.OrderHeader.CustomerInformation;
            orderSQL.ProcessCustomAttributes(customAttributes, "");
            //Assert
            customer.AddressType.Should().BeNullOrEmpty();
      
        }
        [Fact]
        public void ProcessCustomAttributesOrderSql_WhenPartnerOrderModelHasData_ShouldFillTheCorrectDataInOrder()
        {
            //Arrange
            var service = CreateDefaultServiceBase();
            var orderSQL = new OrderSQL();
            orderSQL.SetOrderHeader(new OrderHeaderSQL());
            orderSQL.SetOrderPartnerInfo(null, null, null, "A", null);
            var customAttributes = new List<OrderPartnerCustomAttributesSQL>()
            {
                new OrderPartnerCustomAttributesSQL("AccountName","Account"),
                new OrderPartnerCustomAttributesSQL("Currency","C"),
                new OrderPartnerCustomAttributesSQL("StartDate","2020-12-01"),
                new OrderPartnerCustomAttributesSQL("FulfilmentType","F")

            };
            //Act
            orderSQL.ProcessCustomAttributes(customAttributes, "");
            //Assert
            orderSQL.OrderPartnerInfo.AccountName.Should().Be("Account");
            orderSQL.Currency.Should().Be("C");
            orderSQL.OrderPartnerInfo.StartDate.Should().Be(DateTime.Parse("2020-12-01"));
            orderSQL.OrderPartnerInfo.AccountName.Should().Be("Account");
            orderSQL.OrderPartnerCustomAttributes.Should().BeNullOrEmpty();


            //Arrange
            orderSQL = new OrderSQL();
            orderSQL.SetOrderHeader(new OrderHeaderSQL());
            orderSQL.SetOrderPartnerInfo(null, null, null, null, null);
            //Act
            orderSQL.ProcessCustomAttributes(null,"");
            //Assert
            orderSQL.OrderPartnerInfo.AccountName.Should().BeNullOrEmpty();
            orderSQL.Currency.Should().BeNullOrEmpty();
            orderSQL.OrderPartnerInfo.StartDate.Should().BeNull();
            orderSQL.OrderPartnerInfo.AccountName.Should().BeNullOrEmpty();
            orderSQL.OrderPartnerCustomAttributes.Should().BeNullOrEmpty();
        }

        private PartnerOrderCreationCommand FillPartnerOrderCreationCommand(PartnerOrderModel partnerOrder)
        {
            if(partnerOrder.Pricing == null)
            {
                partnerOrder.Pricing = new PartnerPricingModel();
            }
            CustomerInfoCommand customerInfo = null;
            List<CustomAttributesCommand> customAttributes;
            if (partnerOrder.CustomerInfo != null)
            {
                customerInfo = new CustomerInfoCommand(partnerOrder.CustomerInfo.StreetType, partnerOrder.CustomerInfo.BirthDate, partnerOrder.CustomerInfo.StateOrRegion, partnerOrder.CustomerInfo.Phone, buyerName : partnerOrder.CustomerInfo.FullName, partnerOrder.CustomerInfo.AddressLine1, partnerOrder.CustomerInfo.AddressLine2, partnerOrder.CustomerInfo.AddressLine3, partnerOrder.CustomerInfo.AddressLine4, partnerOrder.CustomerInfo.Email, partnerOrder.CustomerInfo.Nationality, partnerOrder.CustomerInfo.StreetType, partnerOrder.CustomerInfo.City, partnerOrder.CustomerInfo.Province, partnerOrder.CustomerInfo.Occupation, partnerOrder.CustomerInfo.IdCard, partnerOrder.CustomerInfo.PostalCode, partnerOrder.CustomerInfo.Gender, partnerOrder.CustomerInfo.StreetName, partnerOrder.CustomerInfo.BusinessName, parsedName: new ParsedName()
                {
                    GivenName = partnerOrder.CustomerInfo.Name,
                    MiddleName = null,
                    Surname1 = partnerOrder.CustomerInfo.Surname1,
                    Surname2 = partnerOrder.CustomerInfo.Surname2
                });
            }
            customAttributes = new List<CustomAttributesCommand>();
            if (partnerOrder.CustomAttributes?.Any() ?? false)
                partnerOrder.CustomAttributes.ForEach(p => customAttributes.Add(new CustomAttributesCommand(p.Key, p.Value)));
            return new PartnerOrderCreationCommand(partnerOrder.Id, partnerOrder.MarketplaceId, customerInfo, customAttributes, partnerOrder.MarketplaceOrderId, partnerOrder.OrderStatus, partnerOrder.PurchaseDate, partnerOrder.LastUpdateDate, partnerOrder.CountryURI, partnerOrder.QuantityOrdered, partnerOrder.Pricing.PricingId, partnerOrder.Pricing.YearKms, partnerOrder.Pricing.TermInMonths, partnerOrder.Pricing.InsuranceMonthFee, partnerOrder.Pricing.Price, partnerOrder.Pricing.AnnualMileageUnit, partnerOrder.Pricing.MonthFee, partnerOrder.CountrySource, partnerOrder.Owner, partnerOrder.ReservationId, partnerOrder.CampaignId);
        }

        [Fact]
        public void CreateMockOrder_WithBadParameters_ShouldReturnArgumentException()
        {
            Dictionary<string, string> dict = null;
            //Arrage
            var service = CreateDefaultServiceMockSecondary();
            var command = new InsertPartnerOrderCommand(null, "LDA");
            //Act
            Action act = () => service.Object.CreateMockOrder(null, out dict);
            //Assert
            act.Should().Throw<ArgumentNullException>("mockOrder required");

            //Arrage
            service = CreateDefaultServiceMockSecondary();
            var data = FillPartnerOrderCreationCommand();
            data.MarketplaceId = null;
            //Act
            act = () => service.Object.CreateMockOrder(data, out dict);
            //Assert
            act.Should().Throw<ArgumentNullException>("marketplaceIdParam required");
        }          
        [Fact]
        public void CreateMockOrder_WithCorrectData_ShouldReturnAResponse()
        {
            var resultFromProcessExternalOrder = FillProcessOrderResults();

            //Arrange
            var service = CreateDefaultServiceMockSecondary();
            var result = service.Object.CreateMockOrder(FillPartnerOrderCreationCommand(), out _);
            //Assert
            result.OperationId.Should().Be(resultFromProcessExternalOrder.Order.OmegaId);
            result.Url.Should().Be(resultFromProcessExternalOrder.Order.CountryURI);
            result.FinalStock.Should().Be(resultFromProcessExternalOrder.FinalStock);
        }
        [Fact]
        public void ValidateLDAOrder_When_Should()
        {
            //Arrange
            var errorDescription = new Dictionary<string, List<string>>();
            var service = CreateDefaultServiceBase();
            service.Setup(p => p.ValidatePartnerCustomerInfoRequiredFields(
                It.IsAny<string>(), It.IsAny<PartnerCustomerInformationModel>(),
                out errorDescription));
            //Act
            var result = service.Object.ValidateLDAOrder("", FillPartnerOrderModel(), out errorDescription);
            //Assert
            result.Should().BeTrue("No errors");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            errorDescription.Add("error", new List<string>() { "error" });
            service = CreateDefaultServiceMockSecondary();
            service.Setup(p => p.ValidatePartnerCustomerInfoRequiredFields(
                It.IsAny<string>(), It.IsAny<PartnerCustomerInformationModel>(),
                out errorDescription));
            //Act
            result = service.Object.ValidateLDAOrder("", FillPartnerOrderModel(), out errorDescription);
            //Assert
            result.Should().BeFalse("Errors");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            errorDescription.Add("error", new List<string>() { "error" });
            service = CreateDefaultServiceMockSecondary();
            service.Setup(p => p.ValidatePartnerCustomerInfoRequiredFields(
                It.IsAny<string>(), It.IsAny<PartnerCustomerInformationModel>(),
                out errorDescription));
            //Act
            Action act = () => service.Object.ValidateLDAOrder("", null, out errorDescription);
            //Assert
            act.Should().Throw<ArgumentNullException>("No partnerOrder");

        }
        [Fact]
        public void ValidatePartnerCustomerInfoRequiredFields_WhenLDA_ShouldCustomerShouldHaveSomeInfo()
        {
            //Arrange
            Dictionary<string, List<string>> errorDescription = new Dictionary<string, List<string>>();
            PartnerCustomerInformationModel customerInfo = FillCustomerInfoModel();
            var service = CreateDefaultServiceBase();
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().BeEmpty("All required data filled");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.Province = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("Province empty");

            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.StateOrRegion = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("StateOrRegion empty");

            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.City = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("City empty");

            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.PostalCode = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("PostalCode empty");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.Nationality = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("Nationality empty");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.StreetType = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("StreetType empty");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            customerInfo = FillCustomerInfoModel();
            customerInfo.StreetName = "";
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("StreetName empty");


            //Arrange
            errorDescription = new Dictionary<string, List<string>>();
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.LDA.MarketplaceId, null, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("Customer null");

            //Arrange - other martketplace Email required
            customerInfo = FillCustomerInfoModel();
            customerInfo.Email = "";
            errorDescription = new Dictionary<string, List<string>>();
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.CarMarket.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().NotBeEmpty("Email null");

            //Arrange - other martketplace Email only required
            customerInfo = new PartnerCustomerInformationModel();
            customerInfo.Email = "mail";
            errorDescription = new Dictionary<string, List<string>>();
            //Act
            service.Object.ValidatePartnerCustomerInfoRequiredFields(MarketplaceEnum.CarMarket.MarketplaceId, customerInfo, out errorDescription);
            //Assert
            errorDescription.Should().BeEmpty("Email with data");
        }

        private static PartnerCustomerInformationModel FillCustomerInfoModel()
        {
            return new PartnerCustomerInformationModel()
            {
                Province = "-",
                StateOrRegion = "-",
                City = "-",
                PostalCode = "-",
                Nationality = "-",
                StreetType = "-",
                StreetName = "-",
                Email = "-",
            };
        }

        private Mock<PartnerOrderService> CreateDefaultServiceMockSecondary(Mock<IOrderRepository> orderRepositoryParam = null, Mock<IOwnerRepository> ownerRepositoryParam = null, Mock<IStockRepository> stockRepositoryParam = null)
        {
            return CreateDefaultServiceBase(orderRepositoryParam, ownerRepositoryParam,stockRepositoryParam, true);
        }

        private Mock<PartnerOrderService> CreateDefaultServiceBase(Mock<IOrderRepository> orderRepositoryParam=null, Mock<IOwnerRepository> ownerRepositoryParam = null, Mock<IStockRepository> stockRepositoryParam = null, bool mockService = false)
        {
            string stockWarning;
            Dictionary<string, List<string>> dict2 = new Dictionary<string, List<string>>();
            Dictionary<string, string> dict = new Dictionary<string, string>();

            ownerRepository.Setup(p => p.GetOwnerByCountryCode(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>())).ReturnsAsync(FillOwner());

            serviceBusMessageRepository.Setup(p => p.AddAsync(It.IsAny<ServiceBusMessageSQL>()));

            stockRepository.Setup(p => p.ProcessExternalOrder(It.IsAny<OrderHeaderCreationData>(),                
               out dict,
               out stockWarning)).Returns(FillProcessOrderResults());

            orderRepository.Setup(p => p.GetOrderInfoById(It.IsAny<string>(), It.IsAny<IdType>())).Returns(FillOrderInfoSB());

            Mock<QueueClient> queueClient = new Mock<QueueClient>();

            /// <param name="stockRepository"></param>
            /// <param name="orderRepository"></param>
            /// <param name="mapper"></param>
            /// <param name="plasmaLogger"></param>
            /// <param name="campaignRepository"></param>
            /// <param name="marketplaceDelegationRepository"></param>
            /// <param name="serviceBusMessageRepository"></param>
            /// <param name="ownerRepository"></param>
            /// <param name="serviceSettings"></param>
            /// <param name="httpClientFactory"></param>
            /// <param name="serviceBusGeneric"></param>
            var service = new Mock<PartnerOrderService>(
                stockRepositoryParam?.Object ?? stockRepository.Object,
                orderRepositoryParam?.Object ?? orderRepository.Object,
                mapper.Object,
                plasmaLogger.Object,
                campaignRepository.Object,
                marketplaceDelegationRepository.Object,
                serviceBusMessageRepository.Object,
                ownerRepositoryParam?.Object??ownerRepository.Object,
                serviceSettings,
                httpClientFactory.Object,
                topicSender.Object,
                null,
                null
                )
            {
                CallBase = true
            };          
            if (mockService)
            {        
                service.Setup(p => p.ValidatePartnerCustomerInfoRequiredFields(It.IsAny<string>(), It.IsAny<PartnerCustomerInformationModel>(), out dict2));
                string newUrl = "www.newurl.com";
                var tuple = (true, newUrl);
                service.Setup(p => p.WaitForValidationAsync(newUrl, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(tuple);


                service.Setup(p => p.AwaitPartnerValidation(It.IsAny<string>())).ReturnsAsync(true);

                service.Setup(p => p.SendSBMessage(It.IsAny<ProcessOrderResults>(), It.IsAny<OrderActions>())).ReturnsAsync(true);               

                service.Setup(p => p.FillResponseAfterCreationAsync(It.IsAny<PartnerOrderCreationCommand>(), It.IsAny<ProcessOrderResults>())).ReturnsAsync(FillPartnerOrderResponseModel());

                service.Setup(p => p.SendProcessBusBase(It.IsAny<List<ProcessBusBase>>(), It.IsAny<List<ProcessOrderResults>>())).ReturnsAsync(FillDictionarystringResponse());

                service.Setup(p => p.ProcessReminders(It.IsAny<PartnerOrderCreationCommand>(), It.IsAny<ProcessOrderResults>()));
            }
            service.Setup(p => p.SendRealMessage(It.IsAny<OrderMessage>(), It.IsAny<string>())).ReturnsAsync(new Response()).Verifiable();

            //From Service Base
            service.Setup(p => p.FillOrderMessageByOrderSql(It.IsAny<OrderActions>(), It.IsAny<OrderInfoSB>(), It.IsAny<List<string>>())).Returns(OrderServiceObjectsFactory.FillOrderMessage());

            return service;
        }

        private Dictionary<string, Response> FillDictionarystringResponse()
        {
            Dictionary<string, Response> responses = new Dictionary<string, Response>();
            responses.Add("123", new Response()
            {
                message = "-",
                messageBody = "-",
                messageId = "123",
                result = true
            });
            return responses;
        }

        private OwnerSQL FillOwner()
        {
            return new OwnerSQL()
            {
            };
        }

        private OrderInfoSB FillOrderInfoSB()
        {
            return new OrderInfoSB()
            {
                CountryCode = "ES",
                OrderStatus = "Processed",
                CampaignGroupId = "1",
                CampaignId = "1",
                LastUpdateDate = DateTime.Now,
                MarketplaceId = "LDA",
                MonthFee = 120,
                NumberOfOrderItems = 1,
                OmegaOrderId = "123456",
                OrderHeaderStatus = "Validated",
                PartnerOrderId = "123",
                Price = null,
                PricingId = "123",
                Quantity = 1,
                YearKms = 10000,
                TermInMonths = 12,
                PartnerOrderItemId = "",
                PurchaseDate = DateTime.Now
            };
        }

        private PartnerOrderResponseModel FillPartnerOrderResponseModel()
        {
            return new PartnerOrderResponseModel()
            {
                FinalStock = 0,
                OperationId = "1",
                Url = "www.newurl.es"
            };
        }

        private PartnerOrderModel FillPartnerOrderModel()
        {
            return new PartnerOrderModel()
            {
                CampaignId = "123",
                CountrySource = "ES",
                MarketplaceId = "LDA",
                OrderStatus = "Processed",
                Pricing = new PartnerPricingModel()
            };
        }

        private PartnerOrderCreationCommand FillPartnerOrderCreationCommand()
        {
            CustomerInfoCommand customerInfo = null;
            var partnerOrder = FillPartnerOrderModel();
            if (partnerOrder.CustomerInfo != null)
            {
                customerInfo = new CustomerInfoCommand(partnerOrder.CustomerInfo.StreetType, partnerOrder.CustomerInfo.BirthDate, partnerOrder.CustomerInfo.StateOrRegion, partnerOrder.CustomerInfo.Phone, buyerName: partnerOrder.CustomerInfo.FullName, partnerOrder.CustomerInfo.AddressLine1, partnerOrder.CustomerInfo.AddressLine2, partnerOrder.CustomerInfo.AddressLine3, partnerOrder.CustomerInfo.AddressLine4, partnerOrder.CustomerInfo.Email, partnerOrder.CustomerInfo.Nationality, partnerOrder.CustomerInfo.StreetType, partnerOrder.CustomerInfo.City, partnerOrder.CustomerInfo.Province, partnerOrder.CustomerInfo.Occupation, partnerOrder.CustomerInfo.IdCard, partnerOrder.CustomerInfo.PostalCode, partnerOrder.CustomerInfo.Gender, partnerOrder.CustomerInfo.StreetName, partnerOrder.CustomerInfo.BusinessName, parsedName: new ParsedName()
                {
                    GivenName = partnerOrder.CustomerInfo.Name,
                    MiddleName = null,
                    Surname1 = partnerOrder.CustomerInfo.Surname1,
                    Surname2 = partnerOrder.CustomerInfo.Surname2
                });
            }
            var customAttributes = new List<CustomAttributesCommand>();

            if (partnerOrder.CustomAttributes?.Any() ?? false)
                partnerOrder.CustomAttributes.ForEach(p => customAttributes.Add(new CustomAttributesCommand(p.Key, p.Value)));

            return new PartnerOrderCreationCommand(partnerOrder.Id, partnerOrder.MarketplaceId, customerInfo, customAttributes, partnerOrder.MarketplaceOrderId, partnerOrder.OrderStatus, partnerOrder.PurchaseDate, partnerOrder.LastUpdateDate, partnerOrder.CountryURI, partnerOrder.QuantityOrdered, partnerOrder.Pricing.PricingId, partnerOrder.Pricing.YearKms, partnerOrder.Pricing.TermInMonths, partnerOrder.Pricing.InsuranceMonthFee, partnerOrder.Pricing.Price, partnerOrder.Pricing.AnnualMileageUnit, partnerOrder.Pricing.MonthFee, partnerOrder.CountrySource, partnerOrder.Owner, partnerOrder.ReservationId, partnerOrder.CampaignId);
        }
        private ProcessOrderResults FillProcessOrderResults()
        {
            return new ProcessOrderResults(new OrderSQL()
            {
                AmazonItemOrderId = "123"
            }, true, "", 0);
        }

        private OrderHeaderSQL FillOrderHeaderSQL()
        {
            return new OrderHeaderSQL()
            {
                AmazonOrderId="123",
                CustomerInformation = new CustomerSQL()
                {
                    BuyerName="Name"
                }
            };
        }
    }
}

y me piden que cubra MapOrderFromPartnerOrder, así que hazlo siguiendo el ejemplo de los test que ya están hechos