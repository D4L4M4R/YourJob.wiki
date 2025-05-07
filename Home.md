[Fact]
public void ParseOrder_WithMappingAndCustomerInfo_TranslatesFieldsCorrectly()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockMapper = new Mock<IMapper>();
    var mockOrdersRepo = new Mock<IOrdersCosmosRepository>();
    var mockCampaignRepo = new Mock<ICampaignCosmosRepository>();
    var mockOmegaComm = new Mock<IOmegaServiceCommunicator>();
    var mockPartnerService = new Mock<IPartnerService>();
    var mockMasterData = new Mock<IMasterDataService>();

    var serviceSettings = Options.Create(new ServiceSettings());
    var partnerSettings = Options.Create(new PartnerSettings());

    var tenant = "tenant1";
    var campaign = new CampaignDocument { CountrySourceParsed = "FR", CountrySource = "FR", MarketplaceId = "A1" };

    var mappingDict = new MappingDictionary(tenant, campaign.CountrySourceParsed, new List<MappingDictionary.MappingValue>
    {
        new("CL", "Rue", FieldType.o_streetType),
        new("Engineer", "Ingénieur", FieldType.o_occupation),
        new("Male", "Homme", FieldType.o_gender),
        new("ES", "FR", FieldType.o_nationality),
    });

    mockMasterData.Setup(m => m.MapDataBetweenTenants(tenant, campaign.CountrySourceParsed)).Returns(mappingDict);

    var order = new PartnerOrderModel
    {
        CustomerInfo = new Omega.Business.Partner.Models.Customer.CustomerModel
        {
            StreetType = "CL",
            Occupation = "Engineer",
            Gender = "Male",
            Nationality = "ES"
        }
    };

    var sut = new TestableOrderServiceBase(
        serviceSettings,
        partnerSettings,
        mockLogger.Object,
        mockMapper.Object,
        mockOrdersRepo.Object,
        mockCampaignRepo.Object,
        mockOmegaComm.Object,
        mockPartnerService.Object,
        mockMasterData.Object);

    // Act
    var result = sut.CallParseOrder(order, campaign, tenant);

    // Assert
    result.CustomerInfo.StreetType.Should().Be("Rue");
    result.CustomerInfo.Occupation.Should().Be("Ingénieur");
    result.CustomerInfo.Gender.Should().Be("Homme");
    result.CustomerInfo.Nationality.Should().Be("FR");
    result.Owner.Should().Be("FR");
    result.CountrySource.Should().Be("FR");
}
