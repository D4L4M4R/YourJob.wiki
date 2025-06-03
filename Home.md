[Theory]
[InlineData(RequestTypeEnum.CampaignReactivation, CampaignActions.SubmitCampaignMarketplace, true)]
[InlineData(RequestTypeEnum.SubmitCampaign, CampaignActions.SubmitCampaignMarketplace, true)]
[InlineData(RequestTypeEnum.ChangePrice, CampaignActions.UpdateCampaignMarketplace, false)]
[InlineData(RequestTypeEnum.CampaignCloseOperation, CampaignActions.CloseOperation, false)]
[InlineData(RequestTypeEnum.ChangeStockCancelOrder, CampaignActions.UpdateStock, false)]
[InlineData(RequestTypeEnum.ChangeStockDecrease, CampaignActions.UpdateStock, false)]
[InlineData(RequestTypeEnum.ChangeStockIncrease, CampaignActions.UpdateStock, false)]
[InlineData(RequestTypeEnum.ChangeStockNewOrder, CampaignActions.UpdateStock, false)]
public void ProcessCampaignOtherOperation_Should_SetCorrectAction_And_PublicationStatus(
    RequestTypeEnum requestType,
    CampaignActions expectedAction,
    bool expectPublicationErrorDetailSet)
{
    // Arrange
    var service = CreateService();
    var errorDetail = string.Empty;
    var campaignGroupSubmission = new CampaignGroupSubmission();
    var campaignsToCreateOrder = new List<FullCampaignSQL>();
    bool createAutoOrder = false;
    var campaignGroupCountryDelegation = new CampaignGroupCountryDelegation
    {
        PublicationStatus = null,
        PublicationErrorDetail = null
    };
    var currentStatus = CampaignMarketplaceStatus.Published;

    // Act
    var resultAction = service.InvokeNonPublicMethod<CampaignActions>(
        "ProcessCampaignOtherOperation",
        requestType,
        errorDetail,
        campaignGroupSubmission,
        campaignsToCreateOrder,
        createAutoOrder,
        campaignGroupCountryDelegation,
        currentStatus
    );

    // Assert
    resultAction.Should().Be(expectedAction);

    if (expectPublicationErrorDetailSet)
    {
        campaignGroupCountryDelegation.PublicationErrorDetail.Should().Be(errorDetail);
    }

    if (requestType == RequestTypeEnum.ChangeStockCancelOrder ||
        requestType == RequestTypeEnum.ChangeStockDecrease ||
        requestType == RequestTypeEnum.ChangeStockIncrease ||
        requestType == RequestTypeEnum.ChangeStockNewOrder)
    {
        campaignGroupCountryDelegation.PublicationStatus.Should().Be(currentStatus == CampaignMarketplaceStatus.UpdatingStock ||
                                                                      currentStatus == CampaignMarketplaceStatus.UpdatingStockNewCampaign
                                                                      ? CampaignMarketplaceStatus.Published.ToString()
                                                                      : currentStatus.ToString());
    }
    else
    {
        campaignGroupCountryDelegation.PublicationStatus.Should().Be(currentStatus.ToString());
    }
}
