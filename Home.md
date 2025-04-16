public static Mock<DbSet<T>> CreateMockDbSet<T>(params T[] elements) where T : class
{
    var queryable = elements.AsQueryable();

    var mockSet = new Mock<DbSet<T>>();
    mockSet.As<IQueryable<T>>().Setup(m => m.Provider).Returns(queryable.Provider);
    mockSet.As<IQueryable<T>>().Setup(m => m.Expression).Returns(queryable.Expression);
    mockSet.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(queryable.ElementType);
    mockSet.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(() => queryable.GetEnumerator());

    return mockSet;
}



[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var mockRequest = new Mock<RequestSQL>();
    mockRequest.Setup(x => x.Open());
    mockRequest.SetupGet(x => x.Id).Returns(1);

    var cgcd = new TestCampaignGroupCountryDelegationSQL
    {
        CampaignGroup = new CampaignGroupSQL { Id = 100 },
        CountryDelegation = new CountryDelegationSQL { Id = 200 }
    };

    var review = new RequestDataReview
    {
        CampaignGroupId = 100,
        CountryDelegationId = 200,
        RequestId = 1,
        EntityId = "123"
    };

    var campaignGroupMockSet = CreateMockDbSet(cgcd);
    var requestsMockSet = CreateMockDbSet(mockRequest.Object);

    var context = new Mock<SQLContext>("FakeConnectionString");
    context.Setup(c => c.CampaignGroupCountryDelegation).Returns(campaignGroupMockSet.Object);
    context.Setup(c => c.Requests).Returns(requestsMockSet.Object);
    context.Setup(c => c.SaveChanges()).Returns(1);

    var marketplaceId = "mk";

    // Act
    var result = _requestRepository.Object.SolveErroredRequest_WithContext(
        context.Object, review, RequestErrorTypeEnum.SoldWithError, marketplaceId);

    // Assert
    Assert.True(cgcd.CancelCalled);
    mockRequest.Verify(x => x.Open(), Times.Once);
    context.Verify(x => x.SaveChanges(), Times.Once);
    result.Result.Should().BeTrue();
    result.MarketplaceId.Should().Be(marketplaceId);
    result.Id.Should().Be("123");
}
