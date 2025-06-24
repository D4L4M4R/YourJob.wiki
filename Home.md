Ahora de esta clase necesito cubrir los métodos ListOrderToCompleteDetailsWithContext, GetByMarketplaceOrderIdWithContext, ExistsByMarketplaceOrderIdWithContext:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Infrastructure;
using Infrastructure.MarketplaceModels;
using Microsoft.EntityFrameworkCore;
using Omega.Business.Base.Enums;
using Omega.Business.Enums;
using Omega.Business.Partner.Models.Order;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Runtime.CompilerServices;
using static Infrastructure.InfrastructureConstants;

[assembly: InternalsVisibleTo("RepositorySQLServerTest")]
[assembly: InternalsVisibleTo("DynamicProxyGenAssembly2")]
namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// Repository to access Order Header Table
    /// </summary>
    public partial class OrderRepository
    {

        /// <summary>
        /// Get a list of orders to fill details. Without items or in PendingPrice status
        /// </summary>
        /// <returns>List of order headers</returns>
        [ExcludeFromCodeCoverage]
        public List<OrderHeaderToComplete> ListOrderToCompleteDetails()
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return ListOrderToCompleteDetailsWithContext(_dbContext);
            }
        }

        internal virtual List<OrderHeaderToComplete> ListOrderToCompleteDetailsWithContext(SQLContext _dbContext)
        {
            List<OrderHeaderToComplete> orderHeaders = null;
            string preProcesed = OrderStatusEnum.PreProcessed.ToString();
            string processed = OrderHeaderStatus.Processed.ToString();
            string error = OrderStatusEnum.Error.ToString();

            orderHeaders = _dbContext.OrderHeaders
                    .Where(oh =>
                    (oh.Orders.Count() == 0 && oh.OrderStatus != error)
                    || (oh.OrderStatus == processed && oh.Orders.Any(p => p.OrderStatus == preProcesed)))
                    .Select(o => new OrderHeaderToComplete()
                    {
                        Id = o.Id,
                        CountryDelegationId = o.CountryDelegation.Id,
                        MarketplaceOrderId = o.AmazonOrderId
                    }).ToList();

            return orderHeaders;
        }

        /// <summary>
        /// Get a list of orders to read ZIP of Customized INFO. Without items or in PendingPrice status
        /// </summary>
        /// <returns>List of order headers</returns>
        [ExcludeFromCodeCoverage]
        public List<OrderHeaderToReadCustomizedInfo> ListOrderToReadCustomizedInfo()
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return ListOrderToReadCustomizedInfoWithContext(_dbContext);
            }
        }

        internal protected List<OrderHeaderToReadCustomizedInfo> ListOrderToReadCustomizedInfoWithContext(SQLContext _dbContext)
        {
            List<OrderHeaderToReadCustomizedInfo> orderHeaders = null;
            string readingCustomizedInfo = OrderStatusEnum.ReadingCustomizedInfo.ToString();
            orderHeaders = _dbContext.OrderHeaders
                .Where(x => x.Orders.Any(p => p.OrderStatus == readingCustomizedInfo))
                .Select(oh => new OrderHeaderToReadCustomizedInfo()
                {
                    Id = oh.Id,
                    CountryDelegationId = oh.CountryDelegation.Id,
                    OrderStatus = oh.OrderStatus,
                    PurchaseDate = oh.PurchaseDate,
                    AmazonOrderId = oh.AmazonOrderId,
                    LastUpdateDate = oh.LastUpdateDate,
                    Locale = oh.CountryDelegation.Owner.CountryCode,
                    OwnerSubscriptionKey = oh.CountryDelegation.Owner.Subscription,
                    NumberOfOrderItems = oh.NumberOfOrderItems,
                    MarketplaceId = oh.CountryDelegation.MarketplaceDelegation.MarketplaceId,
                    Orders = oh.Orders.Select(p => new OrderHeaderToReadCustomizedInfo.OrdersToReadCustomizedInfo()
                    {
                        Id = p.Id,
                        BuyerCustomizedInfo = p.BuyerCustomizedInfo,
                        OrderStatus = p.OrderStatus,
                        OmegaId = p.OmegaId,
                        CampaignId = p.Campaign.Id,
                        OptionValue = p.OptionValue,
                        PriceDeltaValue = p.PriceDeltaValue,
                        AmazonItemOrderId = p.AmazonItemOrderId,
                        Currency = p.Currency,
                        MonthFee = p.MonthFee,
                        Price = p.Price,
                        PricingId = p.PricingId,
                        Quantity = p.Quantity,
                        TermInMonths = p.TermInMonths,
                        YearKms = p.YearKms,
                        PricingGroups = p.Campaign.CampaignGroup.PricingGroups.Select(pg => new OrderHeaderToReadCustomizedInfo.OrdersToReadCustomizedInfo.PricingGroupToReadCustomizedInfo()
                        {
                            MonthFee = pg.MonthFee,
                            PricingId = pg.PricingId,
                            TermInMonths = pg.TermInMonths,
                            YearKms = pg.YearKms
                        }),
                        //Deprecated //p.Campaign.CampaignOffers
                        Offers = null,
                        CampaignGroupId = p.Campaign.CampaignGroup.Id,
                        CampaignOmegaId = p.Campaign.OmegaId
                    })
                }).ToList();
            return orderHeaders;
        }

        /// <summary>
        /// Gets an order by Marketplace Id
        /// </summary>
        /// <param name="mkOrderId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public OrderHeaderSQL GetByMarketplaceOrderId(string mkOrderId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetByMarketplaceOrderIdWithContext(_dbContext, mkOrderId);
            }
        }

        internal virtual OrderHeaderSQL GetByMarketplaceOrderIdWithContext(SQLContext _dbContext, string mkOrderId)
        {
            return _dbContext.OrderHeaders
                .Include(x => x.Orders).ThenInclude(p => p.OrderAmazonInfo)
                .Include(x => x.Orders).ThenInclude(p => p.OrderContractInfo)
                .Include(x => x.Orders).ThenInclude(p => p.OrderFactInfo)
                .Include(x => x.Orders).ThenInclude(p => p.OrderPartnerInfo)
                .SingleOrDefault(p => p.AmazonOrderId == mkOrderId);
        }

        /// <summary>
        ///Indicates if there is any order with the marketplace order id
        /// </summary>
        /// <param name="mkOrderId"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public bool ExistsByMarketplaceOrderId(string mkOrderId, int countryDelegationId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return ExistsByMarketplaceOrderIdWithContext(_dbContext, mkOrderId, countryDelegationId);
            }
        }

        internal virtual bool ExistsByMarketplaceOrderIdWithContext(SQLContext _dbContext, string mkOrderId, int countryDelegationId)
        {
            return _dbContext.Orders.Any(p => p.AmazonItemOrderId == mkOrderId && p.OrderHeader.AmazonOrderId == mkOrderId && p.OrderHeader.CountryDelegation.Id == countryDelegationId);
        }

        /// <summary>
        /// Very important. We need customer information
        /// </summary>
        /// <param name="mkOrderId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public IEnumerable<OrderHeaderToReadOrdersSQL> GetByMarketplaceOrderIds(List<string> mkOrderId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetByMarketplaceOrderIdsWithContext(mkOrderId, _dbContext);
            }
        }

        internal protected IEnumerable<OrderHeaderToReadOrdersSQL> GetByMarketplaceOrderIdsWithContext(List<string> mkOrderId, SQLContext _dbContext)
        {
            return _dbContext.OrderHeaders
                                .Where(p => mkOrderId.Contains(p.AmazonOrderId)).Select(p => new OrderHeaderToReadOrdersSQL()
                                {
                                    AmazonOrderId = p.AmazonOrderId,
                                    Id = p.Id,
                                    MarketplaceIdEnc = p.CountryDelegation.MarketplaceDelegation.MarketplaceId,
                                    Orders = p.Orders.Select(p => new OrderHeaderToReadOrdersSQL.OrderToReadOrdersSQL()
                                    {
                                        Order = p,
                                        CampaignOmegaId = p.Campaign.OmegaId,
                                        CampaignGroupId = p.Campaign.CampaignGroup.Id.ToString()
                                    }),
                                    OrderStatus = p.OrderStatus,
                                    OwnerId = p.CountryDelegation.Owner.Id,
                                    PurchaseDate = p.PurchaseDate,
                                    OwnerCountryCode = p.CountryDelegation.Owner.CountryCode,
                                    OwnerSubscriptionFilter = p.CountryDelegation.Owner.Subscription,
                                    CountryDelegationId = p.CountryDelegation.Id,
                                    LastUpdateDate = p.LastUpdateDate,
                                    NumberOfOrderItems = p.NumberOfOrderItems
                                }).ToList();
        }

        /// <summary>
        /// Update order header status and the order item status included within it
        /// </summary>
        /// <param name="entity"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public bool UpdateOrderHeaderStatus(OrderHeaderToReadCustomizedInfo entity)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return UpdateOrderHeaderStatusWithContext(entity, _dbContext);
            }
        }

        protected internal bool UpdateOrderHeaderStatusWithContext(OrderHeaderToReadCustomizedInfo entity, SQLContext _dbContext)
        {
            //Assign order items statusses
            if (entity.Orders?.Count() > 0)
            {
                foreach (var orderItemEntity in entity.Orders)
                {
                    //To control what I can modify
                    var orderItemtoModify = _dbContext.Orders.SingleOrDefault(p => p.Id == orderItemEntity.Id);
                    if (orderItemtoModify != null)
                    {
                        string previousStatus = orderItemtoModify.OrderStatus;

                        orderItemtoModify.ModifyInfo(orderItemEntity.OrderStatus,
                            orderItemEntity.PricingId,
                            orderItemEntity.TermInMonths,
                            orderItemEntity.YearKms,
                            orderItemEntity.PriceDeltaValue,
                            orderItemEntity.OptionValue,
                            previousStatus);

                        EvolutionSQL evolutionObj = FillEvolutionOrderItem(orderItemtoModify, previousStatus, null, ActionEvolutionOrder.Update, "Read Buyer Customized Info", "");

                        _dbContext.EntitiesEvolutions.Add(evolutionObj);
                    }
                }
            }
            //To control what I can modify
            var ordertoModify = _dbContext.OrderHeaders.SingleOrDefault(p => p.Id == entity.Id);
            if (ordertoModify != null)
            {
                ordertoModify.SetStatus(entity.OrderStatus);
            }
            _dbContext.SaveChanges();
            return true;
        }

        /// <summary>
        /// Get Order by Order status
        /// </summary>
        /// <param name="status"></param>
        /// <returns></returns>
        public OrderHeaderStatus GetOrderStatusByMkOrderStatus(string status)
        {
            var intEnum = Enum.Parse<MarketplaceOrderStatus>(status);
            switch (intEnum)
            {
                case MarketplaceOrderStatus.Pending:
                    return OrderHeaderStatus.PreProcessed;
                case MarketplaceOrderStatus.Unshipped:
                    return OrderHeaderStatus.Processed;
                case MarketplaceOrderStatus.Shipped:
                    return OrderHeaderStatus.ConfirmedToCustomer;
                case MarketplaceOrderStatus.Canceled:
                    return OrderHeaderStatus.RejectedbyCustomer;
                default:
                    return OrderHeaderStatus.Processed;
            }
        }
        /// <summary>
        /// Update orders
        /// </summary>
        /// <param name="_dbContext"></param>
        /// <param name="currentOrdersIds">Current orders to get</param>
        /// <param name="orderRead">Orders from the MK (they have changed its status)</param>
        /// <param name="orderHeaders">List of object used then by the SB to notify the new status</param>
        /// <param name="errorOrders"></param>
        /// <param name="stockWarningOrders">If there is any stock warning, we have to register them</param>
        /// <returns></returns>
        internal protected virtual bool UpdateOrders(SQLContext _dbContext, List<string> currentOrdersIds, OrdersReadBase orderRead, List<OrderHeaderToReadOrdersSQL> orderHeaders, out List<string> errorOrders, out List<string> stockWarningOrders)
        {
            errorOrders = new List<string>();
            bool result = true;
            bool updateChildren = false;
            stockWarningOrders = new List<string>();
            //Update statuses process - Update header status
            if (currentOrdersIds?.Count > 0)
            {
                //Only the existing ones
                var ordersToUpdate = _dbContext.OrderHeaders
                    .Include(t => t.CustomerInformation)
                    .Include(t => t.CountryDelegation.Owner)
                    .Include(x => x.Orders).ThenInclude(p => p.OrderAmazonInfo)
                    .Include(x => x.Orders).ThenInclude(p => p.OrderContractInfo)
                    .Include(x => x.Orders).ThenInclude(p => p.OrderFactInfo)
                    .Include(x => x.Orders).ThenInclude(p => p.OrderPartnerInfo)
                    .Where(p => currentOrdersIds.Contains(p.AmazonOrderId)).ToList();
                if (ordersToUpdate?.Count > 0)
                {
                    foreach (var orderHeaderFromDatabase in ordersToUpdate)
                    {
                        string warningStockOrder = string.Empty;
                        OrderExternalBase findOrderMK = null;
                        OrderHeaderToReadOrdersSQL orderHeader = null;

                        //Decrypt data
                        orderHeaderFromDatabase.Decrypt();

                        findOrderMK = orderRead.Orders.FirstOrDefault(p => p.MarketplaceOrderId == orderHeaderFromDatabase.AmazonOrderId);
                        if (findOrderMK == null)
                        {
                            errorOrders.Add($"The findOrderMK is null {orderHeaderFromDatabase.AmazonOrderId}");
                        }
                        //To Update in memory the status to use it in the SB. We need the header and the items updated
                        orderHeader = orderHeaders.FirstOrDefault(p => p.Id == orderHeaderFromDatabase.Id);
                        if (orderHeader == null)
                        {
                            errorOrders.Add($"The orderHeaders is null {orderHeaderFromDatabase.Id}");
                        }


                        if (findOrderMK == null || orderHeader == null)
                        {
                            return false;
                        }

                        var newStatus = GetOrderStatusByMkOrderStatus(findOrderMK.OrderStatus).Code;
                        //If the status has changed!!!
                        if (newStatus != orderHeaderFromDatabase.OrderStatus)
                        {
                            string previousOrderHeaderStatus = orderHeader.OrderStatus;
                            //Set the new status in memorio to be notified through the SB
                            orderHeader.OrderStatus = newStatus;
                            orderHeaderFromDatabase.SetLastUpdateDate(findOrderMK.LastUpdateDate);
                            var orderStatus = (MarketplaceOrderStatus)Enum.Parse(typeof(MarketplaceOrderStatus), findOrderMK.OrderStatus);
                            switch (orderStatus)
                            {
                                case MarketplaceOrderStatus.Canceled:
                                    //Update stock when order is canceled.
                                    result = ProcessCancelation(_dbContext, orderHeaderFromDatabase, findOrderMK, previousOrderHeaderStatus, out warningStockOrder);
                                    if (!string.IsNullOrWhiteSpace(warningStockOrder))
                                    {
                                        stockWarningOrders.Add(warningStockOrder);
                                    }
                                    updateChildren = true;
                                    break;

                                case MarketplaceOrderStatus.Unshipped:
                                    //If new status is unshipped, we can read the price TotalAmount
                                    if (findOrderMK is OrderMk)
                                    {
                                        result = ProcessPaymentValidation(_dbContext, orderHeaderFromDatabase, findOrderMK as OrderMk, previousOrderHeaderStatus);
                                    }
                                    break;
                                default:
                                    result = ProcessOtherStatus(_dbContext, orderHeaderFromDatabase, findOrderMK, previousOrderHeaderStatus);
                                    updateChildren = true;
                                    break;
                            }
                            if (!result)
                            {
                                return false;
                            }
                            //Avoid to leave the items with other status
                            if (updateChildren && orderHeaderFromDatabase.Orders.ToList()?.Count > 0)
                            {
                                foreach (var order in orderHeaderFromDatabase.Orders)
                                {
                                    var originalSqlOrderStatus = order.OrderStatus;
                                    //If order is not denied (we want to keep that status), we will change the children  
                                    if (OrderStatusEnum.New(order.OrderStatus) != OrderStatusEnum.DeniedCRA
                                         && OrderStatusEnum.New(order.OrderStatus) != OrderStatusEnum.RejectedbyALD
                                         && OrderStatusEnum.New(order.OrderStatus) != OrderStatusEnum.RejectedByNoStock
                                         && OrderStatusEnum.New(order.OrderStatus) != OrderStatusEnum.RejectedbyTime
                                         && OrderStatusEnum.New(order.OrderStatus) != OrderStatusEnum.RejectedbyMarketplace
                                         && OrderStatusEnum.New(order.OrderStatus) != OrderStatusEnum.RejectedbyCustomer
                                         )
                                    {
                                        order.UpdateStatusOrderFromHeaderStatus(orderHeaderFromDatabase.OrderStatus, originalSqlOrderStatus);

                                        EvolutionSQL evolutionObj = FillEvolutionOrderItem(order, originalSqlOrderStatus, null, ActionEvolutionOrder.UpdateStatus, "OrderRepository", string.Empty);
                                        _dbContext.EntitiesEvolutions.Add(evolutionObj);
                                    }
                                }
                            }
                        }
                    }
                }
            }
            return true;
        }

        /// <summary>
        /// When the order read is cancelled
        /// </summary>
        /// <param name="_dbContext"></param>
        /// <param name="orderHeader"></param>
        /// <param name="findOrder"></param>
        /// <param name="previousOrderHeaderStatus"></param>
        /// <param name="stockError"></param>
        /// <returns></returns>
        internal virtual bool ProcessCancelation(SQLContext _dbContext, OrderHeaderSQL orderHeader, OrderExternalBase findOrder, string previousOrderHeaderStatus, out string stockError)
        {
            stockError = null;
            if (orderHeader == null || findOrder == null)
            {
                return false;
            }

            var mkStatus = GetOrderStatusByMkOrderStatus(findOrder.OrderStatus);

            //If the status change, create an evolution
            if (!mkStatus.ToString().Equals(orderHeader.OrderStatus, StringComparison.CurrentCultureIgnoreCase))
            {
                orderHeader.SetStatus(mkStatus.ToString());
                EvolutionSQL evolutionObj = FillEvolution(orderHeader, previousOrderHeaderStatus, findOrder, ActionEvolutionOrder.UpdateStatusCancelation);
                _dbContext.EntitiesEvolutions.Add(evolutionObj);
            }
            if (orderHeader?.Orders?.Any() ?? false)
            {
                bool result = true;
                foreach (var item in orderHeader.Orders)
                {
                    //Generate a new request to change stock price
                    if ((item.Campaign?.Id).HasValue)
                    {
                        try
                        {
                            var campaignGroupCountryDelegations = _dbContext.CampaignGroupCountryDelegation.Include(p => p.CountryDelegation)
                                .Where(x => x.CampaignGroup.Campaigns.Any(y => y.Id == item.Campaign.Id && x.PublicationStatus == CampaignMarketplaceStatus.Published.ToString()));
                            foreach (var campaignGroupCountryDelegation in campaignGroupCountryDelegations)
                            {
                                RequestSQL request = new RequestFactory().RequestToChangeStock(item.Campaign.Id, campaignGroupCountryDelegation.CountryDelegation, 0, Ald.Omega.Dispatcher.Domain.Enums.ChangeStockReasonEnum.OrderCancelation, "", OperationEnum.Increase, item.AmazonItemOrderId);
                                _dbContext.Requests.Add(request);
                            }
                        }
                        catch (Exception ex)
                        {
                            throw new Exception($"Error creating request to change stock {orderHeader?.CountryDelegation.Id}", ex.InnerException);
                        }
                        var mainStock = CheckPreviousStatusMainStock(item.OrderStatus);
                        var countryStock = CheckPreviousStatusCountryStock(item.OrderStatus);
                        result = result && _stockManager.ManageStock(_dbContext, (item.Campaign?.Id).Value, OperationEnum.Increase, item.Quantity, countryStock, mainStock, orderHeader.CountryDelegation?.Owner?.CountryCode, Infraestructure.Enums.StockOperationOrigin.ReadOrderAsync, out int newStock, out stockError, out StockCampaingLog stockLog, item.OmegaId);
                    }
                }
                return result;
            }
            return true;

        }
        /// <summary>
        /// Increase only is the order is not already cancelled and It's not delivered
        /// </summary>
        /// <param name="originalSqlOrderStatus"></param>
        /// <returns></returns>
        private bool CheckPreviousStatusMainStock(string originalSqlOrderStatus)
        {
            try
            {
                //If delivered, not increase because its cancelation doesn't increase the stock
                return !OrderStatusEnum.New(originalSqlOrderStatus).IsCanceled && OrderStatusEnum.New(originalSqlOrderStatus) != OrderStatusEnum.Delivered;
            }
            catch (Exception)
            {
                return false;
            }
        }
        /// <summary>
        /// Increase only where it was in a previous "Pending-signature" status when the order is cancelled
        /// And the main stock applies
        /// </summary>
        /// <param name="originalSqlOrderStatus"></param>
        /// <returns></returns>
        private bool CheckPreviousStatusCountryStock(string originalSqlOrderStatus)
        {
            OrderStatusEnum status;
            try
            {
                status = OrderStatusEnum.New(originalSqlOrderStatus);
                switch (status)
                {
                    //Previous statuses to "Pending-signature"
                    case OrderStatusEnum os when
                    (os == OrderStatusEnum.PreProcessed
                    || os == OrderStatusEnum.Processed
                    || os == OrderStatusEnum.Open
                    || os == OrderStatusEnum.Validated
                    || os == OrderStatusEnum.CreditRiskInitiated
                    || os == OrderStatusEnum.InAnalysisCRA
                    || os == OrderStatusEnum.WaitingForCustomer
                    || os == OrderStatusEnum.AcceptedCRA):
                        return false;
                }
                return CheckPreviousStatusMainStock(originalSqlOrderStatus);
            }
            catch (Exception)
            {
                return false;
            }
        }

        /// <summary>
        /// When the order read change from Pending to Unshipped
        /// </summary>
        /// <param name="_dbContext"></param>
        /// <param name="order"></param>
        /// <param name="findOrder"></param>
        /// <param name="previousOrderHeaderStatus"></param>
        /// <returns></returns>
        private bool ProcessPaymentValidation(SQLContext _dbContext, OrderHeaderSQL order, OrderMk findOrder, string previousOrderHeaderStatus)
        {
            if (order == null || findOrder == null)
            {
                return false;
            }
            DynamicNameParser dynamicNameParser = null;
            var mkStatus = GetOrderStatusByMkOrderStatus(findOrder.OrderStatus);

            order.SetOrderTotal(double.TryParse(findOrder.OrderTotal.ToString(), out var orderTotal) ? orderTotal : 0);
            order.SetStatus(mkStatus.ToString());
            order.CustomerInformation.SetAddressInfo(findOrder.ShippingAddress?.AddressLine1, findOrder.ShippingAddress?.AddressLine2, findOrder.ShippingAddress?.AddressLine3, null, findOrder.BuyerName);
            try
            {
                dynamicNameParser = new DynamicNameParser(findOrder.ParsedBuyerName);
                order.CustomerInformation.SetBuyerDetailInfo(dynamicNameParser.GivenName, dynamicNameParser.MiddleName, dynamicNameParser.Surname1, dynamicNameParser.Surname2);
            }
            catch
            {
                order.CustomerInformation.SetBuyerDetailInfo("", "", "", "");
            }

            order.CustomerInformation.SetName(findOrder.ShippingAddress?.Name);

            try
            {
                dynamicNameParser = new DynamicNameParser(findOrder.ShippingAddress?.ParsedName);
                order.CustomerInformation.SetCustomerDetailInfo(dynamicNameParser.GivenName, dynamicNameParser.MiddleName, dynamicNameParser.Surname1, dynamicNameParser.Surname2);
            }
            catch
            {
                order.CustomerInformation.SetCustomerDetailInfo("", "", "", "");
            }

            order.CustomerInformation.SetOtherInfo(findOrder.ShippingAddress?.Phone, findOrder.BuyerEmail, findOrder.ShippingAddress?.PostalCode, findOrder.ShippingAddress?.City, findOrder.ShippingAddress?.AddressType, findOrder.ShippingAddress?.CountryCode, findOrder.ShippingAddress?.County, findOrder.ShippingAddress?.District, findOrder.ShippingAddress?.StateOrRegion);

            EvolutionSQL evolutionObj = FillEvolution(order, previousOrderHeaderStatus, findOrder, ActionEvolutionOrder.UpdateStatusPayment);
            _dbContext.EntitiesEvolutions.Add(evolutionObj);
            return true;
        }
        /// <summary>
        /// When the order read change to other state
        /// </summary>
        /// <param name="_dbContext"></param>
        /// <param name="orderHeader"></param>
        /// <param name="findOrder"></param>
        /// <param name="previousOrderHeaderStatus"></param>
        /// <returns></returns>
        private bool ProcessOtherStatus(SQLContext _dbContext, OrderHeaderSQL orderHeader, OrderExternalBase findOrder, string previousOrderHeaderStatus)
        {

            if (orderHeader == null || findOrder == null)
            {
                return false;
            }
            var mkStatus = GetOrderStatusByMkOrderStatus(findOrder.OrderStatus);
            if (mkStatus.ToString().ToUpper() != orderHeader.OrderStatus.ToString().ToUpper())
            {
                orderHeader.SetStatus(mkStatus.ToString());
                EvolutionSQL evolutionObj = FillEvolution(orderHeader, previousOrderHeaderStatus, findOrder, ActionEvolutionOrder.UpdateStatus);
                _dbContext.EntitiesEvolutions.Add(evolutionObj);
            }
            orderHeader.SetLastUpdateDate(findOrder.LastUpdateDate);
            return true;
        }

        internal protected virtual bool InsertOrders(SQLContext _dbContext, List<string> newOrdersId, OrdersReadBase orderRead)
        {
            List<OrderHeaderSQL> newOrders = null;
            //New orders - Insert headers
            if (newOrdersId?.Count > 0)
            {
                newOrders = new List<OrderHeaderSQL>();
                if (orderRead == null)
                {
                    return false;
                }
                var ordersToInsert = orderRead.Orders.Where(p => newOrdersId.Contains(p.MarketplaceOrderId));
                foreach (var order in ordersToInsert)
                {
                    var mkStatus = GetOrderStatusByMkOrderStatus(order.OrderStatus);
                    if (order is OrderMk)
                    {
                        OrderHeaderSQL newOrderHeader = FillOrderHeaderByOrderMK(order as OrderMk, mkStatus, orderRead.CountryDelegationId, _dbContext);
                        if (newOrderHeader != null)
                        {
                            newOrders.Add(newOrderHeader);
                        }
                        else
                        {
                            throw new Exception($"The orderHeader couldn't be filled by the order {order.MarketplaceOrderId}");
                        }
                    }
                    else if (order is PartnerOrderModel)
                    {
                        OrderHeaderSQL newOrderHeader = FillOrderHeaderByOrderPartner(order as PartnerOrderModel, mkStatus, orderRead.CountryDelegationId, _dbContext);
                        if (newOrderHeader != null)
                        {
                            newOrders.Add(newOrderHeader);
                        }
                        else
                        {
                            throw new Exception($"The orderHeader couldn't be filled by the order {order.MarketplaceOrderId}");
                        }
                    }
                }
                foreach (var newOrder in newOrders)
                {
                    //newOrder.Encrypt();
                    _dbContext.OrderHeaders.Add(newOrder);
                    //To get the new Id
                    try
                    {
                        _dbContext.SaveChanges();
                    }
                    catch (Exception)
                    {
                        return false;
                    }
                    EvolutionSQL evolutionObj = FillEvolution(newOrder, null, null, ActionEvolutionOrder.Create);

                    _dbContext.EntitiesEvolutions.Add(evolutionObj);
                    try
                    {
                        _dbContext.SaveChanges();
                    }
                    catch
                    {
                        return false;
                    }
                }
            }
            return true;
        }
        /// <summary>
        /// Fill the OrderHeaderSQL to be inserted
        /// </summary>
        /// <param name="order">Order read from Am</param>
        /// <param name="status">Status for the order header. Calculated with the status received from Amz</param>
        /// <param name="countryDelegationId">Country Delegation id</param>
        /// <param name="_dbContext">DBContext</param>
        /// <returns></returns>
        private OrderHeaderSQL FillOrderHeaderByOrderPartner(PartnerOrderModel order, OrderHeaderStatus status, int countryDelegationId, SQLContext _dbContext)
        {
            var countryDelegation = _dbContext.CountryDelegations.Single(p => p.Id == countryDelegationId);

            var newOrderHeader = new OrderHeaderSQL(order.MarketplaceOrderId,
                status.ToString(),
                1,
                1,
                false,
                order.PurchaseDate,
                order.LastUpdateDate.ToUniversalTime(), countryDelegation);

            var addressLine1 = string.IsNullOrWhiteSpace(order.CustomerInfo?.AddressLine1) ? $"{order.CustomerInfo?.StreetType} {order.CustomerInfo?.StreetName}" : order.CustomerInfo?.AddressLine1;

            newOrderHeader.SetCustomerInformation(addressLine1,
                order.CustomerInfo?.AddressLine2,
                order.CustomerInfo?.AddressLine3,
                order.CustomerInfo?.AddressLine4,
                order.CustomerInfo?.FullName,
                order.CustomerInfo?.Name,
                string.Empty,
                order.CustomerInfo?.Surname1,
                order.CustomerInfo?.Surname2,
                order.CustomerInfo?.FullName,
                order.CustomerInfo?.Name,
                string.Empty,
                order.CustomerInfo?.Surname1,
                order.CustomerInfo?.Surname2,
                order.CustomerInfo?.Phone,
                order.CustomerInfo?.City,
                order.CustomerInfo?.StateOrRegion,
                null,
                null,
                order.CustomerInfo?.PostalCode,
                order.CustomerInfo?.Province,
                null,
                order.CustomerInfo?.Email,
                order.CustomerInfo?.IdCard,
                order.CustomerInfo?.Gender,
                order.CustomerInfo?.BirthDate.ToString(),
                order.CustomerInfo?.Nationality,
                order.CustomerInfo?.Province,
                order.CustomerInfo?.Occupation,
                order.CustomerInfo?.StreetName,
                order.CustomerInfo?.StreetType);

            return newOrderHeader;
        }

        /// <summary>
        /// Fill the OrderHeaderSQL to be inserted
        /// </summary>
        /// <param name="order">Order read from Am</param>
        /// <param name="status">Status for the order header. Calculated with the status received from Amz</param>
        /// <param name="countryDelegationId">Country Delegation id</param>
        /// <param name="_dbContext">DBContext</param>
        /// <returns></returns>
        private OrderHeaderSQL FillOrderHeaderByOrderMK(OrderMk order, OrderHeaderStatus status, int countryDelegationId, SQLContext _dbContext)
        {
            var countryDelegation = _dbContext.CountryDelegations.First(cd => cd.Id == countryDelegationId);

            string buyerGivenName;
            string buyerMiddleName;
            string buyerSurname1;
            string buyerSurname2;
            string givenName;
            string middleName;
            string surname1;
            string surname2;

            try
            {
                var dynamicNameParser = new DynamicNameParser(order.ParsedBuyerName);
                buyerGivenName = dynamicNameParser.GivenName;
                buyerMiddleName = dynamicNameParser.MiddleName;
                buyerSurname1 = dynamicNameParser.Surname1;
                buyerSurname2 = dynamicNameParser.Surname2;
            }
            catch
            {
                buyerGivenName = string.Empty;
                buyerMiddleName = string.Empty;
                buyerSurname1 = string.Empty;
                buyerSurname2 = string.Empty;
            }

            try
            {
                var dynamicNameParser = new DynamicNameParser(order.ShippingAddress?.ParsedName);
                givenName = dynamicNameParser.GivenName;
                middleName = dynamicNameParser.MiddleName;
                surname1 = dynamicNameParser.Surname1;
                surname2 = dynamicNameParser.Surname2;
            }
            catch
            {
                givenName = string.Empty;
                middleName = string.Empty;
                surname1 = string.Empty;
                surname2 = string.Empty;
            }

            var newOrderHeader = new OrderHeaderSQL(order.MarketplaceOrderId,
                status.ToString(),
                order.NumberOfItemsUnshipped,
                0,
                order.IsPrime,
                order.PurchaseDate,
                order.LastUpdateDate.ToUniversalTime(), countryDelegation);


            newOrderHeader.SetCustomerInformation(order.ShippingAddress?.AddressLine1,
                order.ShippingAddress?.AddressLine2,
                order.ShippingAddress?.AddressLine3,
                null,
                order.BuyerName,
                buyerGivenName,
                buyerMiddleName,
                buyerSurname1,
                buyerSurname2,
                order.ShippingAddress?.Name,
                givenName,
                middleName,
                surname1,
                surname2,
                order.ShippingAddress?.Phone,
                order.ShippingAddress?.City,
                order.ShippingAddress?.CountryCode,
                order.ShippingAddress?.District,
                order.ShippingAddress?.County,
                order.ShippingAddress?.PostalCode,
                order.ShippingAddress?.StateOrRegion,
                order.ShippingAddress?.AddressType,
                order.BuyerEmail,
                null,
                null,
                null,
                null,
                order.ShippingAddress?.StateOrRegion,
                null,
                $"{order.ShippingAddress?.AddressLine1} {order.ShippingAddress?.AddressLine2} {order.ShippingAddress?.AddressLine3}",
                null);
            return newOrderHeader;
        }

        internal protected virtual bool UpdateLastTime(SQLContext _dbContext, OrdersReadBase orderRead)
        {
            //Update the last data read
            CountryDelegationSQL delegation = null;
            delegation = _dbContext.CountryDelegations.SingleOrDefault(x => x.Id == orderRead.CountryDelegationId);

            if (delegation != null && orderRead.LastUpdate.HasValue)
            {
                DateTime dt = orderRead.LastUpdate.Value;
                DateTime dtAux = new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, 0, DateTimeKind.Utc);
                delegation.LastTimeOrderRead = dtAux;
                return true;
            }
            return false;

        }
        /// <summary>
        /// Process Orders LastUpdate
        /// New orders and order that has changed its status
        /// </summary>
        /// <param name="currentOrdersIds"></param>
        /// <param name="newOrdersId"></param>
        /// <param name="orderRead"></param>
        /// <param name="orderHeaders">Orders headers to update status to notify through service bus</param>
        /// <param name="errorOrders">error orders</param>
        /// <param name="stockWarningOrders">stock warning in the orders processing</param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public bool ProcessOrdersLastUpdate(List<string> currentOrdersIds, List<string> newOrdersId, OrdersReadBase orderRead, List<OrderHeaderToReadOrdersSQL> orderHeaders, out List<string> errorOrders, out List<string> stockWarningOrders)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return ProcessOrdersLastUpdateWithContext(currentOrdersIds, newOrdersId, orderRead, orderHeaders, out errorOrders, out stockWarningOrders, _dbContext);
            }
        }

        internal protected bool ProcessOrdersLastUpdateWithContext(List<string> currentOrdersIds, List<string> newOrdersId, OrdersReadBase orderRead, List<OrderHeaderToReadOrdersSQL> orderHeaders, out List<string> errorOrders, out List<string> stockWarningOrders, SQLContext _dbContext)
        {
            stockWarningOrders = new List<string>();
            errorOrders = null;
            using (var transaction = _dbContext.Database.BeginTransaction())
            {
                bool result = false;
                try
                {
                    result =
                        UpdateOrders(_dbContext, currentOrdersIds, orderRead, orderHeaders, out errorOrders, out stockWarningOrders) &&
                        InsertOrders(_dbContext, newOrdersId, orderRead) &&
                        UpdateLastTime(_dbContext, orderRead);

                    if (!result)
                    {
                        transaction.Rollback();
                        return false;
                    }
                    _dbContext.SaveChanges();
                    transaction.Commit();
                    return true;
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }
            }
        }

        /// <summary>
        /// Get master data info to obtain the identifiers of the main entities
        /// </summary>
        /// <param name="id"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public MasterDataSQL GetMasterDataInfo(string id)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetMasterDataInfoWithContext(id, _dbContext);
            }
        }

        internal protected MasterDataSQL GetMasterDataInfoWithContext(string id, SQLContext _dbContext)
        {
            MasterDataSQL result = null;
            result = (from o in _dbContext.Orders
                      where o.GuidIdentification == id
                      select new MasterDataSQL()
                      {
                          CampaignId = o.Campaign.OmegaId,
                          CountrySource = o.OrderHeader.CountryDelegation.Owner.CountryCode,
                          OrderId = o.OmegaId,
                          Id = id,
                          amazonClientId = o.OrderHeader.CountryDelegation.AmzPayClientId,
                          amazonSellerId = o.OrderHeader.CountryDelegation.AmzPaySellerId,
                          orderStatus = o.OrderStatus
                      }).SingleOrDefault();
            result = result != null ? result.Decrypt() as MasterDataSQL : null;
            return result;
        }

        /// <summary>
        /// Fill evolution object
        /// </summary>
        /// <param name="order"></param>
        /// <param name="originalSqlOrderStatus"></param>
        /// <param name="findOrder"></param>
        /// <param name="action"></param>
        /// <returns></returns>
        private EvolutionSQL FillEvolution(OrderHeaderSQL order, string originalSqlOrderStatus, OrderExternalBase findOrder, ActionEvolutionOrder action)
        {
            return new EvolutionSQL(order.Id,
                order.CountryDelegation,
                EntityTypeEnum.OrderHeader,
                action?.Description,
                DateTime.Now.ToUniversalTime(),
                "Process new updated orders from Marketplace",
                string.IsNullOrWhiteSpace(originalSqlOrderStatus) ? $"From {originalSqlOrderStatus} to {order.OrderStatus} status. Original mk status {findOrder?.OrderStatus}" : string.Empty,
                originalSqlOrderStatus,
                order.OrderStatus);
        }

        /// <summary>
        /// Get Order Headers by country
        /// </summary>
        /// <param name="locale"></param>
        /// <param name="pageSize"></param>
        /// <param name="pageNumber"></param>
        /// <param name="searchStringInto"></param>
        /// <param name="creationDateFrom"></param>
        /// <param name="creationDateTo"></param>
        /// <param name="status"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public List<OrderHeaderSQL> GetOrdersByCountry(string locale, int pageSize = 2, int pageNumber = 1, string searchStringInto = null, string creationDateFrom = null, string creationDateTo = null, string status = null)
        {
            using (var context = new SQLContext(connectionString))
            {
                return GetOrdersByCountryWithContext(locale, pageSize, pageNumber, searchStringInto, creationDateFrom, creationDateTo, status, context);
            }
        }

        internal protected List<OrderHeaderSQL> GetOrdersByCountryWithContext(string locale, int pageSize, int pageNumber, string searchStringInto, string creationDateFrom, string creationDateTo, string status, SQLContext context)
        {
            IQueryable<OrderHeaderSQL> data = null;
            try
            {
                data = (context.OrderHeaders
                        .Include(p => p.CustomerInformation)
                        .Include(p => p.Orders)
                        .ThenInclude(p => p.Campaign)
                        .ThenInclude(p => p.StockCampaign)
                        .Include(p => p.Orders)
                        .ThenInclude(p => p.Campaign)
                        .ThenInclude(p => p.Images)
                         .Include(p => p.Orders)
                        .ThenInclude(p => p.Campaign)
                        .ThenInclude(p => p.CampaignGroup)
                        .ThenInclude(p => p.PricingGroups)
                        .Include(x => x.Orders)
                        .ThenInclude(x => x.Campaign)
                        .ThenInclude(x => x.CampaignGroup)
                        .ThenInclude(x => x.Car)
                        .ThenInclude(x => x.CampaignParent)
                        .Include(x => x.Orders).ThenInclude(p => p.OrderAmazonInfo)
                        .Include(x => x.Orders).ThenInclude(p => p.OrderContractInfo)
                        .Include(x => x.Orders).ThenInclude(p => p.OrderFactInfo)
                        .Include(x => x.Orders).ThenInclude(p => p.OrderPartnerInfo)
                           .OrderByDescending(x => x.LastUpdateDate)
                            .Where(t => t.CountryDelegation.Owner.CountryCode == locale)).AsQueryable();

                if ((!String.IsNullOrEmpty(searchStringInto)) || (!String.IsNullOrEmpty(creationDateFrom)) || (!String.IsNullOrEmpty(creationDateTo)))
                {
                    DateTime? date1 = (creationDateFrom != null && DateTime.TryParse(creationDateFrom, out var dateFrom)) ? new DateTime(dateFrom.Year, dateFrom.Month, dateFrom.Day, 0, 0, 0) : (DateTime?)null;
                    DateTime? date2 = (creationDateTo != null && DateTime.TryParse(creationDateTo, out var dateTo)) ? new DateTime(dateTo.Year, dateTo.Month, dateTo.Day, 23, 59, 59) : (DateTime?)null;
                    string searchString = (searchStringInto ?? string.Empty);

                    data = data.Where(t =>
                            (t.AmazonOrderId.Contains(searchString)
                            || t.Orders.Count(p => p.AmazonItemOrderId.Contains(searchString)) > 0
                            || (t.Orders.Count(p => p.OmegaId == searchString) > 0)
                            || t.CustomerInformation.BuyerName.Contains(searchString)
                            || t.CustomerInformation.Name.Contains(searchString)
                            || t.Id.ToString() == searchString)
                         ).AsQueryable();
                    if (date1.HasValue)
                    {
                        data = data.Where(t =>
                           t.LastUpdateDate >= date1).AsQueryable();
                    }
                    if (date2.HasValue)
                    {
                        data = data.Where(t =>
                           t.LastUpdateDate <= date2).AsQueryable();
                    }
                }
                if (!string.IsNullOrEmpty(status))
                {
                    data = data.Where(t => t.Orders.Count(p => p.OrderStatus == status) > 0).AsQueryable();
                }
                var finalData = data.OrderByDescending(p => p.Id).Skip((pageNumber - 1) * pageSize).Take(pageSize).ToList();

                //Decrypt the data before returning it
                finalData.ForEach(x => x.Decrypt());
                return finalData;
            }
            catch
            {
                return null;
            }
        }
    }
}

Esta es la clase que ya existe:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoFixture;
using FluentAssertions;
using Infraestructure.Enums;
using Infrastructure;
using Infrastructure.MarketplaceModels;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Moq;
using Omega.Business.Base.Enums;
using Omega.Business.Enums;
using Omega.Business.Partner.Models.Order;
using RepositorySQLServer;
using RepositorySQLServer.Repositories;
using RepositorySQLServer.Repositories.Interfaces;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using Xunit;
using static Ald.Omega.Dispatcher.Domain.OrderHeaderToReadCustomizedInfo;
using static Infrastructure.InfrastructureConstants;
using static RepositorySQLServer.Repositories.OrderRepository;
using ChangeStockReasonEnum = Ald.Omega.Dispatcher.Domain.Enums.ChangeStockReasonEnum;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class OrderRepositoryOrderHeaderTest_ExtendedL1
    {
        Fixture fixture;
        IConfiguration MokConfiguration { get; set; }
        Mock<IStockRepository> MokStockRepository{ get; set; }
        Mock<IEmailRepository> MokEmailRepository { get; set; }
        Mock<ICountryDelegationRepository> MokCountryDelegationRepository { get; set; }
        Mock<IStockManager> MockStockManager { get; set; }
        Mock<IPlasmaLogger> MockPlasmaLogger { get; set; }



        public OrderRepositoryOrderHeaderTest_ExtendedL1()
        {
            fixture = new Fixture() { RepeatCount = 1 }; 
            fixture.Behaviors.Remove(new ThrowingRecursionBehavior());
            fixture.Behaviors.Add(new OmitOnRecursionBehavior());

            MokConfiguration = new ConfigurationBuilder().Build();
            MokStockRepository = new Mock<IStockRepository>() { CallBase = true };
            MokEmailRepository = new Mock<IEmailRepository>() { CallBase = true };
            MokCountryDelegationRepository = new Mock<ICountryDelegationRepository>() { CallBase = true };
            MockStockManager = new Mock<IStockManager>() { CallBase = true };
            MockPlasmaLogger = new Mock<IPlasmaLogger>() { CallBase = true };
        }

        [Fact]
        public void ListOrderToReadCustomizedInfoWithContext_WithOrders_ShouldReturnResults()
        {   
            int stock = 1;
            int campaignId = 99;
            int campaignParentId = 900;
            int countryDelegationId = 1;
            int campaignGroupId = 1;
            var campaignStatus = CampaignStatus.Created;
            var publicationStatus = CampaignMarketplaceStatus.Published;

            var initOrderStatus = OrderStatusEnum.Processed.Description;
            var initLastUpdateOmega = DateTime.UtcNow;

            var existingParentGUID = Guid.NewGuid().ToString();

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            context.SaveChanges();

            var orderRepository = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);
            var order = context.Orders.First();
            order.OrderStatus = OrderStatusEnum.ReadingCustomizedInfo.ToString();
            context.Orders.Update(order);
            context.SaveChanges();
            //Act
            var result = orderRepository.ListOrderToReadCustomizedInfoWithContext(context);

            //Assert                
            result.Should().HaveCountGreaterThan(0);

        }

        [Fact]
        public void GetByMarketplaceOrderIdsWithContext_WithOrders_ShouldReturnResults()
        {
            int stock = 1;
            int campaignId = 99;
            int campaignParentId = 900;
            int countryDelegationId = 1;
            int campaignGroupId = 1;
            var campaignStatus = CampaignStatus.Created;
            var publicationStatus = CampaignMarketplaceStatus.Published;

            var initOrderStatus = OrderStatusEnum.Processed.Description;
            var initLastUpdateOmega = DateTime.UtcNow;

            var existingParentGUID = Guid.NewGuid().ToString();

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            context.SaveChanges();

            var orderRepository = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);

            var amazonOrderId = "amazon1";
            var order = context.OrderHeaders.First();
            order.AmazonOrderId = amazonOrderId;
            context.OrderHeaders.Update(order);
            context.SaveChanges();
            //Act
            var result = orderRepository.GetByMarketplaceOrderIdsWithContext(new List<string> { amazonOrderId },context);

            //Assert                
            result.Should().HaveCountGreaterThan(0);
        }

        [Fact]
        public void ProcessOrdersLastUpdateWithContext_WithOrders_ShouldReturnTrue()
        {
            int stock = 1;
            int campaignId = 99;
            int campaignParentId = 900;
            int countryDelegationId = 1;
            int campaignGroupId = 1;
            var campaignStatus = CampaignStatus.Created;
            var publicationStatus = CampaignMarketplaceStatus.Published;

            var initOrderStatus = OrderStatusEnum.Processed.Description;
            var initLastUpdateOmega = DateTime.UtcNow;

            var existingParentGUID = Guid.NewGuid().ToString();

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            context.SaveChanges();
            var orderRepository = GetRepository();
            var list = new List<string>();
            orderRepository.Setup(x=> x.UpdateOrders(It.IsAny<SQLContext>(), It.IsAny<List<string>>(), It.IsAny<OrdersReadBase>(), It.IsAny<List<OrderHeaderToReadOrdersSQL>>(), out list, out list)).Returns(true);
            orderRepository.Setup(x => x.InsertOrders(It.IsAny<SQLContext>(), It.IsAny<List<string>>(), It.IsAny<OrdersReadBase>())).Returns(true);
            orderRepository.Setup(x => x.UpdateLastTime(It.IsAny<SQLContext>(), It.IsAny<OrdersReadBase>())).Returns(true);

            //Act
            var result = orderRepository.Object.ProcessOrdersLastUpdateWithContext(new List<string>(), new List<string>(), null, new List<OrderHeaderToReadOrdersSQL>(), out list, out list, context);

            //Assert                
            result.Should().BeTrue();
        }

        [Fact]
        public void GetMasterDataInfoWithContext_WithOrders_ShouldReturnData()
        {
            int stock = 1;
            int campaignId = 99;
            int campaignParentId = 900;
            int countryDelegationId = 1;
            int campaignGroupId = 1;
            var campaignStatus = CampaignStatus.Created;
            var publicationStatus = CampaignMarketplaceStatus.Published;

            var initOrderStatus = OrderStatusEnum.Processed.Description;
            var initLastUpdateOmega = DateTime.UtcNow;

            var existingParentGUID = Guid.NewGuid().ToString();

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            context.SaveChanges();

            var orderRepository = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);

            var id = context.Orders.First().GuidIdentification;

            //Act
            var result = orderRepository.GetMasterDataInfoWithContext(id, context);

            //Assert                
            result.Should().NotBeNull();
        }

        [Fact]
        public void GetOrdersByCountryWithContext_WithOrders_ShouldReturnData()
        {
            int stock = 1;
            int campaignId = 99;
            int campaignParentId = 900;
            int countryDelegationId = 1;
            int campaignGroupId = 1;
            var campaignStatus = CampaignStatus.Created;
            var publicationStatus = CampaignMarketplaceStatus.Published;

            var initOrderStatus = OrderStatusEnum.Processed.Description;
            var initLastUpdateOmega = DateTime.UtcNow;

            var existingParentGUID = Guid.NewGuid().ToString();

            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();

            (new InitDatabaseObjectMother(context)).InitOrderCampaign(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            context.SaveChanges();

            var orderRepository = new OrderRepository(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object);

            var owner = context.Owners.First().CountryCode;
            var orderHeader = context.OrderHeaders.First();
            //Act
            var result = orderRepository.GetOrdersByCountryWithContext(owner, 10, 1, orderHeader.Id.ToString(), DateTime.MinValue.ToString(), DateTime.MaxValue.ToString(), orderHeader.OrderStatus, context);

            //Assert                
            result.Should().NotBeNull();
            result.Should().HaveCountGreaterThan(0);
        }

        private Mock<OrderRepository> GetRepository()
        {
            return new Mock<OrderRepository>(MokConfiguration, MokStockRepository.Object, MokEmailRepository.Object, MokCountryDelegationRepository.Object, MockStockManager.Object, MockPlasmaLogger.Object)
            {
                CallBase = true
            };
        }

        private static DbContextOptions<SQLContext> CreateOptions()
        {
            SqliteConnection connection = CreateConnection();

            var options = new DbContextOptionsBuilder<SQLContext>()
                .UseSqlite(connection)
                .Options;
            return options;
        }

        private static SqliteConnection CreateConnection()
        {
            //Arrange
            var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:"};
            var connection = new SqliteConnection(connectionStringBuilder.ToString());
            return connection;
        }
    }
}




Nota: Recuerda que los métodos del test no tienen que llevar "WithContext" en el nombre.