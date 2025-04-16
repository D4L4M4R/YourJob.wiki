public class RequestRepositoryTest_L0
{
    private readonly Mock<SQLContext> _mockContext;
    private readonly RequestRepository _repository;

    public RequestRepositoryTest_L0()
    {
        _mockContext = new Mock<SQLContext>("FakeConnectionString"); // O usa constructor sin parámetros si lo tienes

        var mockConfiguration = new Mock<IConfiguration>();
        _repository = new RequestRepository(mockConfiguration.Object);
    }
}


[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var request = new Mock<RequestSQL>();
    var cgcd = new Mock<CampaignGroupCountryDelegationSQL>();

    var review = new RequestDataReview
    {
        Request = request.Object,
        CampaignGroupCountryDelegation = cgcd.Object
    };

    var context = new Mock<SQLContext>("fake");
    context.Setup(c => c.Attach(request.Object));
    context.Setup(c => c.Attach(cgcd.Object));
    context.Setup(c => c.SaveChanges()).Returns(1);

    var repo = new RequestRepository(Mock.Of<IConfiguration>());

    // Act
    var result = repo.SolveErroredRequest_WithContext(context.Object, review, RequestErrorTypeEnum.SoldWithError, "mp");

    // Assert
    cgcd.Verify(x => x.CancelSoldWithError(), Times.Once);
    request.Verify(x => x.Open(), Times.Once);
    context.Verify(x => x.SaveChanges(), Times.Once);

    Assert.True(result.Result);
    Assert.Equal("mp", result.MarketplaceId);
    Assert.Equal(request.Object.EntityId, result.Id);
}


[Fact]
public async Task GetErroredRequests_WithContext_ShouldReturnFilteredRequests()
{
    // Arrange
    var fakeRequests = new List<RequestSQL>
    {
        new RequestSQL
        {
            Id = 1,
            EntityId = "101",
            CountryDelegation = new CountryDelegationSQL
            {
                Id = 1,
                MarketplaceDelegation = new MarketplaceDelegationSQL { MarketplaceId = "mp1" }
            },
            RequestType = RequestTypeEnum.SubmitCampaign,
            EntityType = EntityTypeEnum.Campaign,
            Date = DateTime.Now
        }
    }.AsQueryable();

    var mockRequestDbSet = new Mock<DbSet<RequestSQL>>();
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.Provider).Returns(fakeRequests.Provider);
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.Expression).Returns(fakeRequests.Expression);
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.ElementType).Returns(fakeRequests.ElementType);
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.GetEnumerator()).Returns(fakeRequests.GetEnumerator());

    var context = new Mock<SQLContext>("fake");
    context.Setup(c => c.Requests).Returns(mockRequestDbSet.Object);

    var repo = new RequestRepository(Mock.Of<IConfiguration>());

    var input = new ErroredRequestsData
    {
        MarketplaceId = "mp1",
        CampaignsId = new List<int> { 101 },
        ErrorType = RequestErrorTypeEnum.PublishingError,
        CountryCode = "ES"
    };

    // Act
    var result = await repo.GetErroredRequests_WithContext(context.Object, input);

    // Assert
    // Aquí puedes verificar resultado o mocks
}

