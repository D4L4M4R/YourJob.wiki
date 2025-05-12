[Theory]
[InlineData("ProcessGenericException")]
[InlineData("ProcessCommunicationException")]
[InlineData("ProcessCloseOperationException")]
[InlineData("SaveCloseErrorToCosmos")]
public async Task InternalMethods_ShouldExecuteCorrectly(string methodName)
{
    // Arrange
    var order = OrderFactory.GetOrderModificationPartners().First();
    var communicationException = new CommunicationException("comm error", System.Net.HttpStatusCode.BadGateway);
    var genericException = new Exception("generic error");
    var closeOpException = new CloseOperationException("close op error")
    {
        PartnerCode = "LDA",
        OperationObject = new { Dummy = "data" },
        Response = "Some response"
    };

    var submitFeedsOrderService = new SubmitFeedsOrderService(
        _ordersCosmosRepository.Object,
        _campaignCosmosRepository.Object,
        _serviceSettings,
        _submissionCosmosRepository.Object,
        _logService.Object,
        _partnerGlobalSettings,
        _closeOperationInfoRepository.Object,
        _httpClientFactory.Object,
        _partnerService.Object,
        _omegaServiceCommunicator.Object
    );

    switch (methodName)
    {
        case "ProcessGenericException":
            var resultGeneric = submitFeedsOrderService.ProcessGenericException(order, genericException, "TestProcess");
            resultGeneric.Should().ContainSingle(e => e.Description.Contains("Generic Error"));
            break;

        case "ProcessCommunicationException":
            var resultComm = submitFeedsOrderService.ProcessCommunicationException(order, communicationException, "TestComm");
            resultComm.Should().ContainSingle(e => e.Description.Contains("Communication Error"));
            break;

        case "ProcessCloseOperationException":
            var resultClose = await submitFeedsOrderService.ProcessCloseOperationException(order, closeOpException);
            resultClose.Should().ContainSingle(e => e.Description.Contains("Close Operation Error"));
            _closeOperationInfoRepository.Verify(x => x.AddAsync(It.IsAny<OperationErrorDocument>()), Times.Once);
            break;

        case "SaveCloseErrorToCosmos":
            await submitFeedsOrderService.SaveCloseErrorToCosmos("error", "LDA", new { test = "object" }, "response");
            _closeOperationInfoRepository.Verify(x => x.AddAsync(It.IsAny<OperationErrorDocument>()), Times.Once);
            break;
    }

    _logService.Verify(x => x.WriteLog(
        It.IsAny<string>(),
        It.IsAny<LogCodes>(),
        It.IsAny<string>(),
        It.IsAny<string>(),
        It.IsAny<string>()), Times.AtLeast(0));
}
