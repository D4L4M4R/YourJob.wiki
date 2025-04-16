public static class TestDbSetHelper
{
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
}



[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var fixture = new Fixture();

    var request = fixture.Build<RequestSQL>()
        .With(x => x.Id, 1)
        .Create();

    var cgcd = fixture.Build<CampaignGroupCountryDelegationSQL>()
        .With(x => x.CampaignGroup, new CampaignGroupSQL { Id = 100 })
        .With(x => x.CountryDelegation, new CountryDelegationSQL { Id = 200 })
        .Create();

    var review = new RequestDataReview
    {
        CampaignGroupId = 100,
        CountryDelegationId = 200,
        RequestId = 1,
        EntityId = "123"
    };

    var mockRequests = TestDbSetHelper.CreateMockDbSet(request);
    var mockCgcd = TestDbSetHelper.CreateMockDbSet(cgcd);

    var context = new Mock<SQLContext>("FakeConnectionString");
    context.Setup(c => c.Requests).Returns(mockRequests.Object);
    context.Setup(c => c.CampaignGroupCountryDelegation).Returns(mockCgcd.Object);
    context.Setup(c => c.SaveChanges()).Returns(1);

    var marketplaceId = "mk";

    // Act
    var result = _requestRepository.Object.SolveErroredRequest_WithContext(
        context.Object, review, RequestErrorTypeEnum.SoldWithError, marketplaceId);

    // Assert
    result.Result.Should().BeTrue();
    result.MarketplaceId.Should().Be(marketplaceId);
    result.Id.Should().Be("123");
}
