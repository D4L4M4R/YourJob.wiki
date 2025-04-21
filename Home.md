[Fact]
public async Task RetryRequestsErrored_WithValidData_ShouldReturnResults()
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

    _requestRepository.Setup(x => x.GetErroredRequests(It.IsAny<ErroredRequestsData>()))
                      .ReturnsAsync(erroredRequests);

    _campaignService.Setup(x => x.CheckErrorsRequestCount(It.IsAny<List<RequestDataReview>>(), It.IsAny<List<string>>(), It.IsAny<string>()))
                    .Returns(new List<CampaignErroredResultData>());

    _campaignService.Setup(x => x.SolveErroredRequests(It.IsAny<List<CampaignErroredResultData>>(), It.IsAny<string>(), It.IsAny<RequestErrorTypeEnum>(), It.IsAny<List<RequestDataReview>>()));

    // Act
    var result = await _campaignService.Object.RetryRequestsErrored(command);

    // Assert
    result.Should().NotBeNull();
    result.Should().BeOfType<List<CampaignErroredResultData>>();
    _requestRepository.Verify(x => x.GetErroredRequests(It.IsAny<ErroredRequestsData>()), Times.Once);
    _campaignService.Verify(x => x.SolveErroredRequests(It.IsAny<List<CampaignErroredResultData>>(), "bI9zPY4iQPI=", RequestErrorTypeEnum.PublishingError, erroredRequests), Times.Once);
}












[Fact]
public async Task RetryRequestsErrored_WithInvalidErrorType_ShouldThrowArgumentException()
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
                Error = "UnknownError",
                MarketplaceId = "bI9zPY4iQPI="
            }
        }
    };

    // Act
    Func<Task> act = async () => await _campaignService.Object.RetryRequestsErrored(command);

    // Assert
    await act.Should().ThrowAsync<ArgumentException>();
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
