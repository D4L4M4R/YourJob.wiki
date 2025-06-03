public static IEnumerable<object[]> GetRequestTypeToActionData()
{
    yield return new object[] { RequestTypeEnum.CampaignReactivation, CampaignActions.SubmitCampaign };
    yield return new object[] { RequestTypeEnum.SubmitCampaign, CampaignActions.SubmitCampaign };
    yield return new object[] { RequestTypeEnum.ChangePrice, CampaignActions.UpdateCampaignMarketplace };
    yield return new object[] { RequestTypeEnum.CampaignCloseOperation, CampaignActions.CloseOperation };
    yield return new object[] { RequestTypeEnum.ChangeStockCancelOrder, CampaignActions.UpdateStock };
    yield return new object[] { RequestTypeEnum.ChangeStockDecrease, CampaignActions.UpdateStock };
    yield return new object[] { RequestTypeEnum.ChangeStockIncrease, CampaignActions.UpdateStock };
    yield return new object[] { RequestTypeEnum.ChangeStockNewOrder, CampaignActions.UpdateStock };
}



[Theory]
[MemberData(nameof(GetRequestTypeToActionData))]
public void ProcessCampaignOtherOperation_ShouldSetExpectedAction(RequestTypeEnum requestType, CampaignActions expectedAction)
{
    // Arrange
    var processor = new ProcessFeedOtherCampaignOperations(
        _campaignGroupRepository.Object,
        _requestRepository.Object,
        _campaignRepository.Object,
        _campaignNotificationManager.Object,
        _orderRepository.Object,
        _serviceBusMessageRepository.Object,
        _mapper.Object,
        _plasmaLogger.Object,
        _countryRepository.Object,
        _queue.Object,
        _campaignSubmitHelper.Object,
        _serviceBusQueueSender.Object,
        _partnerService.Object);

    var errorDetail = "someError";
    var campaignGroupSubmission = new CampaignGroupSubmissionSQL { RequestType = requestType };
    var campaignsToCreateOrder = new List<CampaignSQL>();
    var campaignGroupCountryDelegation = new CampaignGroupCountryDelegationSQL();
    var currentStatus = CampaignMarketplaceStatus.Published;

    var dummy = processor.ProcessCampaignOtherOperation(
        errorDetail,
        campaignGroupSubmission,
        campaignsToCreateOrder,
        ref _,
        campaignGroupCountryDelegation,
        currentStatus);

    // Assert
    dummy.Should().Be(expectedAction);

    switch (expectedAction)
    {
        case CampaignActions.SubmitCampaign:
            campaignGroupCountryDelegation.PublicationErrorDetail.Should().Be(errorDetail);
            break;
        case CampaignActions.UpdateCampaignMarketplace:
        case CampaignActions.CloseOperation:
            campaignGroupCountryDelegation.PublicationStatus.Should().Be(currentStatus.ToString());
            break;
        case CampaignActions.UpdateStock:
            var expectedStatus = (currentStatus == CampaignMarketplaceStatus.UpdatingStock ||
                                  currentStatus == CampaignMarketplaceStatus.UpdatingStockNewCampaign)
                                ? CampaignMarketplaceStatus.Published.ToString()
                                : currentStatus.ToString();

            campaignGroupCountryDelegation.PublicationStatus.Should().Be(expectedStatus);
            break;
    }
}
