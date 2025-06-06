protected internal override async Task<bool> ProcessResultAsync()
{
	List<ProcessBusBase> busOrders = null;
    BuyerCustomizationInfoFactory buyerCustomerInfo = null;
    string error = string.Empty;
    PricingGroupSQL pricingSelected = null;
    OrderStatusEnum newOrderStatus = OrderStatusEnum.Processed;
    if (orderHeaderSQLs != null)
	{
        buyerCustomerInfo = new BuyerCustomizationInfoFactory(_customizationService);
        busOrders = new List<ProcessBusBase>();
        OrderActions actionEnum = OrderActions.Error;
        foreach (var orderHeader in orderHeaderSQLs)
		{
			if (orderHeader.Orders != null)
			{
                foreach (var orderSQL in orderHeader.Orders)
                {
                    if(orderSQL.OrderStatus == OrderStatusEnum.Error.ToString())
                    {
                        continue;
                    }
                    pricingSelected = null;
                    newOrderStatus = OrderStatusEnum.Processed;

                    //When we finish to process the buyerCustomization, we leave the order item with the status of the header (Processed, Rejected, Delivered)
                    var orderHeaderStatusE = OrderHeaderStatus.New(orderHeader.OrderStatus);

                    if (orderHeaderStatusE == OrderHeaderStatus.ConfirmedToCustomer)
                        newOrderStatus = OrderStatusEnum.ConfirmedToCustomer;
                    else if (orderHeaderStatusE == OrderHeaderStatus.RejectedbyCustomer)
                        newOrderStatus = OrderStatusEnum.RejectedbyCustomer;
                    else if (orderHeaderStatusE == OrderHeaderStatus.Processed)
                        newOrderStatus = OrderStatusEnum.Processed;

                    orderSQL.OrderStatus = newOrderStatus.Code;
                    if (!string.IsNullOrWhiteSpace(orderSQL.OptionValue))
                    {
                        try
                        {
                            pricingSelected = buyerCustomerInfo.ReadChoice(orderSQL, orderSQL.OptionValue, orderHeader.PurchaseDate, orderHeader.MarketplaceIdEnc, out error);
                        }
                        catch (Exception ex)
                        {
                            orderSQL.OrderStatus = OrderStatusEnum.Error.ToString();
                            _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Error, orderCustomizedFiles[orderSQL.OmegaId], "Error getting customization.", CustomJsonConvert.SerializeObject(ex));
                            continue;
                        }
                        if (pricingSelected != null)
                        {
                            orderSQL.PricingId = pricingSelected.PricingId;
                            orderSQL.TermInMonths = pricingSelected.TermInMonths;
                            orderSQL.YearKms = pricingSelected.YearKms;
                            if (string.IsNullOrWhiteSpace(orderSQL.Currency))
                            {
                                _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Warning,"",$"No currency read buyer customized Info. € was assigned");
                                orderSQL.Currency = InfrastructureConstants.EUR;
                            }
                        }
                    }
                    if (!string.IsNullOrWhiteSpace(error))
                    {
                        orderSQL.OrderStatus = OrderStatusEnum.Error.ToString();
                        _plasmaLogger.WriteLog(orderSQL.Id.ToString(), LogCodes.Error, string.Empty, error, error);
                        continue;
                    }
                    if(orderSQL.OrderStatus==OrderStatusEnum.Error.ToString())
                        actionEnum = OrderActions.Error;
                    else
                        actionEnum = OrderActions.OrderStatusUpdated;

                    //Push orders to the bus
                    var notifyYearKmsTermInMonths = orderSQL.OrderStatus != OrderStatusEnum.PreProcessed.ToString();
                    busOrders.Add(new ProcessBusBase()
                    {
                        Locale = orderHeader.OwnerSubscriptionKey,
                        BusEntity = new OrderMessage(actionEnum, OrderStatusEnum.New(orderSQL.OrderStatus).Description, OrderHeaderStatus.New(orderHeader.OrderStatus).Description, orderSQL.CampaignOmegaId, orderSQL.CampaignGroupId.ToString(), orderHeader.LastUpdateDate, orderHeader.PurchaseDate, orderHeader.NumberOfOrderItems, orderHeader.AmazonOrderId, orderSQL.AmazonItemOrderId, orderSQL.Quantity, orderSQL.OmegaId, orderSQL.MonthFee, notifyYearKmsTermInMonths ? orderSQL.YearKms : null, notifyYearKmsTermInMonths ? orderSQL.TermInMonths : null, orderSQL.Price, orderSQL.PricingId, orderSQL.OptionValue, null, orderHeader.MarketplaceIdEnc)
                    });
                }
				orderHeader.OrderStatus = OrderHeaderStatus.Processed.ToString();                       

                try
                {
                    _orderRepository.UpdateOrderHeaderStatus(orderHeader);
                }
                catch (Exception ex)
                {
                    _plasmaLogger.WriteLog(orderHeader.Id.ToString(), LogCodes.Error,string.Empty,"Error saving order header when reading OrderCustomizedInfo.", CustomJsonConvert.SerializeObject(ex));
                    return false;
                }
			}
		}
		await SendBusMessage(busOrders, orderHeaderSQLs.FirstOrDefault()?.CountryDelegationId);
	}
	return true;
}



public class BuyerCustomizationInfoFactory
{
	private readonly ICustomizationService _customizationService;

    /// <summary>
    /// Const
    /// </summary>
    /// <param name="customizationService"></param>
	public BuyerCustomizationInfoFactory(ICustomizationService customizationService)
	{
		_customizationService = customizationService;
	}


public PricingGroupSQL ReadChoice(OrderHeaderToReadCustomizedInfo.OrdersToReadCustomizedInfo orderInfo, string choice, DateTime purchaseDate,string marketplaceId, out string error)
{
    List<PricingConditions> pricingConditionsList = null;
    PricingConditions pricingConditions = null;
    PricingGroupSQL pricingGroupSQL = null;
    CampaignOfferSQL activeOffer = null;
    string errorAux = string.Empty;
    if (orderInfo.Offers?.Any() ?? false)
    {
        try
        {
            activeOffer = new ActiveOfferHelper(orderInfo.Offers, purchaseDate, MarketplaceEnum.New(marketplaceId)).GetActiveOffer();
        }
        catch (Exception ex)
        {
            errorAux = $" - Error getting active offer {ex.Message}";
            activeOffer = null;
        }
    }

    pricingConditionsList = MapPricings(orderInfo.PricingGroups, activeOffer?.Pricings.ToList());        

    pricingConditions = ReadChoice(pricingConditionsList, choice, out error);

    if (pricingConditions != null)
    {
        pricingGroupSQL = MapPricingConditionsToPricingSQL(pricingConditions);
    }
    error += errorAux;
    return pricingGroupSQL;
}
...
}