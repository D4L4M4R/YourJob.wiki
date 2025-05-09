public static IEnumerable<object[]> ExceptionScenarios => new List<object[]>
    {
        new object[] { new TaskCanceledException("timeout"), typeof(TaskCanceledException), true },
        new object[] { new ArgumentException("invalid arg"), typeof(ArgumentException), true },
        new object[] { new OmegaAPICommunicationException("omega error", 500), typeof(OmegaAPICommunicationException), true },
        new object[] { new OmegaAPICommunicationException("omega conflict", (int)HttpStatusCode.Conflict), typeof(OmegaAPICommunicationException), false },
        new object[] { new Exception("generic error"), typeof(Exception), true },
    };

    [Theory]
    [MemberData(nameof(ExceptionScenarios))]
    public async Task ProcessOrderPartnerAsync_WhenExceptionThrown_LogsAndThrows(
        Exception exceptionToThrow,
        Type expectedExceptionType,
        bool shouldDeleteOrder)
    {
        // Arrange
        var mockLogger = new Mock<IPlasmaLogger>();
        var mockMapper = new Mock<IMapper>();
        var mockOrdersRepository = new Mock<IOrdersCosmosRepository>();
        var mockCampaignRepository = new Mock<ICampaignCosmosRepository>();
        var mockOmegaService = new Mock<IOmegaServiceCommunicator>();
        var mockPartnerService = new Mock<IPartnerService>();
        var mockMasterDataService = new Mock<IMasterDataService>();
        var mockServiceSettings = new Mock<Microsoft.Extensions.Options.IOptions<ServiceSettings>>();
        var mockPartnerSettings = new Mock<Microsoft.Extensions.Options.IOptions<PartnerSettings>>();

        mockServiceSettings.Setup(x => x.Value).Returns(new ServiceSettings());
        mockPartnerSettings.Setup(x => x.Value).Returns(new PartnerSettings());

        var order = new OrderDocument { MarketplaceOrderId = "123", CountrySource = "ES" };
        var campaign = new CampaignDocument { CountrySourceParsed = "ES", CountrySource = "ES" };
        var partnerTenant = "partnerTenant";

        mockMapper.Setup(m => m.Map<PartnerOrderModel>(It.IsAny<OrderDocument>())).Returns(new PartnerOrderModel());

        mockOmegaService.Setup(s => s.SendOrderToOmegaAPI(It.IsAny<PartnerOrderModel>())).ThrowsAsync(exceptionToThrow);

        var sut = new TestableOrderServiceBase(
            mockServiceSettings.Object,
            mockPartnerSettings.Object,
            mockLogger.Object,
            mockMapper.Object,
            mockOrdersRepository.Object,
            mockCampaignRepository.Object,
            mockOmegaService.Object,
            mockPartnerService.Object,
            mockMasterDataService.Object
        );

        // Act
        Func<Task> act = async () => await sut.CallProcessOrderPartnerAsync(order, campaign, partnerTenant);

        // Assert
        await act.Should().ThrowAsync(expectedExceptionType);

        if (shouldDeleteOrder)
        {
            mockOrdersRepository.Verify(x => x.DeleteAsync(order.Id, order.CountrySource), Times.Once);
        }
        else
        {
            mockOrdersRepository.Verify(x => x.DeleteAsync(It.IsAny<string>(), It.IsAny<string>()), Times.Never);
        }

        mockLogger.Verify(x => x.WriteLog(
            "CreateOrder",
            LogCodes.Error,
            It.Is<string>(msg => msg.Contains(exceptionToThrow.Message)),
            It.IsAny<string>()), Times.AtLeastOnce);
    }