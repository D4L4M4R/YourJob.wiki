Te recuerdo que el constructor de la clase de test es así:

        public CampaignServiceUnitTest_L0()
        {
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));//.Returns(true);

            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _campaignParentRepository = new Mock<ICampaignParentRepository>();
            _mapper = new Mock<IMapper>();
            _entityEvolutionRepository = new Mock<IEntityEvolutionRepository>();
            _orderRepository = new Mock<IOrderRepository>();
            _batchRepository = new Mock<IBatchRepository>();
            _batchCampaignRepository = new Mock<IBatchCampaignRepository>();
            _campaignGroupRepository = new Mock<ICampaignGroupRepository>();
            _campaignOfferRepository = new Mock<ICampaignOfferRepository>();
            _campaignGroupCountryDelegationRepository = new Mock<ICampaignGroupCountryDelegationRepository>();
            _campaignGroupQueries = new Mock<ICampaignGroupQueries>();
            _carSearchersQueryValidator = new Mock<IValidator<CarSearchersQueryCommand>>();
            _campaignsErroredQueryValidator = new Mock<IValidator<CampaignsErroredQueryCommand>>();
            _campaignsErroredSolvingCommand = new Mock<IValidator<CampaignsErroredSolvingCommand>>();
            _requestRepository = new Mock<IRequestRepository>();

            _campaignService = new Mock<OmegaAdminAPI.Services.CampaignService>(_campaignRepository.Object, _campaignParentRepository.Object,
                                _mapper.Object, _entityEvolutionRepository.Object, _orderRepository.Object,
                                _batchRepository.Object, _batchCampaignRepository.Object,
                                _campaignGroupRepository.Object, _plasmaLogger.Object, _campaignOfferRepository.Object,
                                _campaignGroupCountryDelegationRepository.Object, _campaignGroupQueries.Object,
                                _carSearchersQueryValidator.Object, _campaignsErroredQueryValidator.Object, _campaignsErroredSolvingCommand.Object, _requestRepository.Object)
            {
                CallBase = true
            };
            _campaignService.Setup(p => p.GetCampaignASINInfo(It.IsAny<string>(), It.IsAny<string>())).Returns((1, 1));
        }




[Fact]
public async Task RetryRequestsErrored_WithErrorsInCheck_ShouldReturnErrorResults()
{
    // Arrange
    var command = new CampaignsErroredSolvingCommand
    {
        CountryCode = "ES",
        ErroredRequestData = new List<ErroredRequestData>
        {
            new ErroredRequestData
            {
                Id = "123",
                Error = "PublishingError",
                MarketplaceId = "bI9zPY4iQPI="
            }
        }
    };

    var erroredRequests = new List<RequestDataReview>
    {
        new RequestDataReview
        {
            CampaignGroupId = 1,
            CountryDelegationId = 2,
            RequestId = 3,
            PublicationStatus = "PublishingError",
            RequestType = RequestTypeEnum.SubmitCampaign,
            EntityId = "123",
            MarketplaceId = "bI9zPY4iQPI=",
            Date = DateTime.UtcNow
        }
    };

    var errorResult = new CampaignErroredResultData
    {
        Id = "123",
        MarketplaceId = "bI9zPY4iQPI=",
        Result = false,
        Error = "Request not found"
    };

    _requestRepository.Setup(x => x.GetErroredRequests(It.IsAny<ErroredRequestsData>()))
                      .ReturnsAsync(erroredRequests);

    _campaignService.Setup(x => x.CheckErrorsRequestCount(erroredRequests, It.IsAny<List<string>>(), It.IsAny<string>()))
                    .Returns(new List<CampaignErroredResultData> { errorResult });

    // Aunque haya errores, el método sigue llamando a SolveErroredRequests si hay algo que solucionar
    _campaignService.Setup(x => x.SolveErroredRequests(It.IsAny<List<CampaignErroredResultData>>(), It.IsAny<string>(), It.IsAny<RequestErrorTypeEnum>(), It.IsAny<List<RequestDataReview>>()));

    // Act
    var result = await _campaignService.Object.RetryRequestsErrored(command);

    // Assert
    result.Should().NotBeNull();
    result.Should().ContainSingle();
    result[0].Result.Should().BeFalse();
    result[0].Error.Should().Be("Request not found");

    _requestRepository.Verify(x => x.GetErroredRequests(It.IsAny<ErroredRequestsData>()), Times.Once);
    _campaignService.Verify(x => x.SolveErroredRequests(It.IsAny<List<CampaignErroredResultData>>(), It.IsAny<string>(), It.IsAny<RequestErrorTypeEnum>(), It.IsAny<List<RequestDataReview>>()), Times.Once);
}




[Fact]
public async Task RetryRequestsErrored_WithNoErroredRequests_ShouldReturnEmptyList()
{
    // Arrange
    var command = new CampaignsErroredSolvingCommand
    {
        CountryCode = "ES",
        ErroredRequestData = new List<ErroredRequestData>
        {
            new ErroredRequestData
            {
                Id = "123",
                Error = "PublishingError",
                MarketplaceId = "bI9zPY4iQPI="
            }
        }
    };

    _requestRepository.Setup(x => x.GetErroredRequests(It.IsAny<ErroredRequestsData>()))
                      .ReturnsAsync(new List<RequestDataReview>());

    _campaignService.Setup(x => x.CheckErrorsRequestCount(It.IsAny<List<RequestDataReview>>(), It.IsAny<List<string>>(), It.IsAny<string>()))
                    .Returns(new List<CampaignErroredResultData>());

    // Act
    var result = await _campaignService.Object.RetryRequestsErrored(command);

    // Assert
    result.Should().NotBeNull();
    result.Should().BeEmpty();

    _requestRepository.Verify(x => x.GetErroredRequests(It.IsAny<ErroredRequestsData>()), Times.Once);
    _campaignService.Verify(x => x.SolveErroredRequests(It.IsAny<List<CampaignErroredResultData>>(), It.IsAny<string>(), It.IsAny<RequestErrorTypeEnum>(), It.IsAny<List<RequestDataReview>>()), Times.Once);
}
