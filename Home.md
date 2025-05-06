private BookingService GetSut()
{
    return new BookingService(
        mockServiceSettings.Object,
        mockPartnerSettings.Object,
        mockLogger.Object,
        mockMapper.Object,
        mockOrdersRepository.Object,
        mockCampaignRepository.Object,
        mockOmegaServiceCommunicator.Object,
        mockMasterDataService.Object,
        mockPartnerService.Object
    );
}


private readonly Mock<IPlasmaLogger> mockLogger = new();
private readonly Mock<IOrdersCosmosRepository> mockOrdersRepository = new();
private readonly Mock<ICampaignCosmosRepository> mockCampaignRepository = new();
private readonly Mock<IOmegaServiceCommunicator> mockOmegaServiceCommunicator = new();
private readonly Mock<IMasterDataService> mockMasterDataService = new();
private readonly Mock<IPartnerService> mockPartnerService = new();
private readonly Mock<IMapper> mockMapper = new();
private readonly Mock<IOptions<ServiceSettings>> mockServiceSettings = new();
private readonly Mock<IOptions<PartnerSettings>> mockPartnerSettings = new();



public BookingServiceTest_L0()
{
    mockServiceSettings.Setup(x => x.Value).Returns(new ServiceSettings());
    mockPartnerSettings.Setup(x => x.Value).Returns(new PartnerSettings());
}
