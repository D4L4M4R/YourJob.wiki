[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var mockRepo = new Mock<RequestRepository>(_configuration) { CallBase = true };

    var cgcdMock = new Mock<CampaignGroupCountryDelegationSQL>();
    cgcdMock.Setup(x => x.CancelSoldWithError());

    var requestMock = new Mock<RequestSQL>();
    requestMock.Setup(x => x.Open());

    var review = new RequestDataReview
    {
        CampaignGroupId = 1,
        CountryDelegationId = 2,
        RequestId = 3,
        EntityId = "123"
    };

    var mockContext = new Mock<SQLContext>("FakeConnectionString");
    mockContext.Setup(x => x.SaveChanges()).Returns(1);

    mockRepo.Setup(x => x.GetCampaignGroupCountryDelegationSQLFromDatabase(mockContext.Object, 1, 2))
            .Returns(cgcdMock.Object);

    mockRepo.Setup(x => x.GetRequestSQLFromDatabase(mockContext.Object, 3))
            .Returns(requestMock.Object);

    // Act
    var result = mockRepo.Object.SolveErroredRequest_WithContext(
        mockContext.Object, review, RequestErrorTypeEnum.SoldWithError, "mk"
    );

    // Assert
    cgcdMock.Verify(x => x.CancelSoldWithError(), Times.Once);
    requestMock.Verify(x => x.Open(), Times.Once);
    mockContext.Verify(x => x.SaveChanges(), Times.Once);

    result.Result.Should().BeTrue();
    result.MarketplaceId.Should().Be("mk");
    result.Id.Should().Be("123");
}
