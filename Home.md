public Task CallUpdateCampaignStock(OrderDocument order, PartnerOrderResponseModel response, CampaignDocument campaign)
{
    return base.UpdateCampaignStock(order, response, campaign);
}



[Fact]
public async Task UpdateCampaignStock_WhenCampaignIsNull_LogsErrorAndReturns()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();
    var response = OrderFactory.GetPartnerOrderResponseModel();
    var service = GetTestableOrderServiceBase();

    // Act
    await service.CallUpdateCampaignStock(order, response, null);

    // Assert
    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.OrdersReceived,
        It.Is<string>(msg => msg.Contains("Error updating stock in campaign")),
        It.Is<string>(msg => msg.Contains("No campaign to update stock")),
        It.IsAny<string>()), Times.Once);

    _campaignCosmosRepository.Verify(r => r.UpdateCampaignStock(It.IsAny<CampaignDocument>(), It.IsAny<int>()), Times.Never);
}


[Fact]
public async Task UpdateCampaignStock_WhenExceptionThrown_LogsError()
{
    // Arrange
    var order = OrderFactory.GetOrderDocument();
    var response = OrderFactory.GetPartnerOrderResponseModel();
    var campaign = OrderFactory.GetCampaignOrder();

    _campaignCosmosRepository.Setup(r => r.UpdateCampaignStock(campaign, response.FinalStock))
        .Throws(new Exception("update failed"));

    var service = GetTestableOrderServiceBase();

    // Act
    await service.CallUpdateCampaignStock(order, response, campaign);

    // Assert
    _logService.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error updating stock in campaign")),
        It.Is<string>(msg => msg.Contains("update failed")),
        It.IsAny<string>()), Times.Once);
}
