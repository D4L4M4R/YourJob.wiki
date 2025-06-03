[Theory]
[InlineData(RequestTypeEnum.CampaignReactivation, CampaignActions.SubmitCampaign)]
[InlineData(RequestTypeEnum.SubmitCampaign, CampaignActions.SubmitCampaign)]
[InlineData(RequestTypeEnum.ChangePrice, CampaignActions.UpdateCampaignMarketplace)]
[InlineData(RequestTypeEnum.CampaignCloseOperation, CampaignActions.CloseOperation)]
[InlineData(RequestTypeEnum.ChangeStockCancelOrder, CampaignActions.UpdateStock)]
[InlineData(RequestTypeEnum.ChangeStockDecrease, CampaignActions.UpdateStock)]
[InlineData(RequestTypeEnum.ChangeStockIncrease, CampaignActions.UpdateStock)]
[InlineData(RequestTypeEnum.ChangeStockNewOrder, CampaignActions.UpdateStock)]
[InlineData(RequestTypeEnum.UpdateStock, CampaignActions.UpdateStock)] // Para cubrir default
public void ProcessCampaignOtherOperation_ShouldSetExpectedActionAndStatus(RequestTypeEnum requestType, CampaignActions expectedAction)
{
    // Arrange
    var service = new ProcessFeedOtherCampaignOperations(
        _requestRepository.Object,
        _campaignRepository.Object,
        _partnerRepository.Object,
        _campaignService.Object,
        _plasmaLogger.Object,
        _autoOrderService.Object,
        _campaignMapperService.Object);

    var errorDetail = "Some error";
    var campaignGroupSubmission = new CampaignGroupSubmissionSQL { RequestType = requestType };
    var campaignsToCreateOrder = new List<CampaignSQL>();
    var campaignGroupCountryDelegation = new CampaignGroupCountryDelegationSQL
    {
        PublicationStatus = string.Empty,
        PublicationErrorDetail = null
    };

    var currentStatus = CampaignMarketplaceStatus.Published;

    if (requestType == RequestTypeEnum.ChangeStockCancelOrder ||
        requestType == RequestTypeEnum.ChangeStockDecrease ||
        requestType == RequestTypeEnum.ChangeStockIncrease ||
        requestType == RequestTypeEnum.ChangeStockNewOrder ||
        requestType == RequestTypeEnum.UpdateStock)
    {
        currentStatus = CampaignMarketplaceStatus.UpdatingStock;
    }

    var createAutoOrder = false;

    // Act
    var result = service.ProcessCampaignOtherOperation(errorDetail, campaignGroupSubmission, campaignsToCreateOrder, ref createAutoOrder, campaignGroupCountryDelegation, currentStatus);

    // Assert
    result.Should().Be(expectedAction);

    if (requestType == RequestTypeEnum.CampaignReactivation || requestType == RequestTypeEnum.SubmitCampaign)
    {
        campaignGroupCountryDelegation.PublicationErrorDetail.Should().Be(errorDetail);
    }

    if (requestType == RequestTypeEnum.ChangePrice || requestType == RequestTypeEnum.CampaignCloseOperation)
    {
        campaignGroupCountryDelegation.PublicationStatus.Should().Be(currentStatus.ToString());
    }

    if (expectedAction == CampaignActions.UpdateStock)
    {
        var expectedStatus = (currentStatus == CampaignMarketplaceStatus.UpdatingStock || currentStatus == CampaignMarketplaceStatus.UpdatingStockNewCampaign)
            ? CampaignMarketplaceStatus.Published.ToString()
            : currentStatus.ToString();

        campaignGroupCountryDelegation.PublicationStatus.Should().Be(expectedStatus);
    }
}
