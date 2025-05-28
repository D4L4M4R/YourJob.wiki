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