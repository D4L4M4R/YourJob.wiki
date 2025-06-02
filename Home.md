Necesito que me crees los tests para cubrir todos los casos de:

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

NOTA: Para crear el command de tipo OrderCountryPatchCommand, hay un método en los tests llamado FillOrder()