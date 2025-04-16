[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var requestId = 1;
    var campaignGroupId = 2;
    var countryDelegationId = 3;

    var review = new RequestDataReview
    {
        RequestId = requestId,
        CampaignGroupId = campaignGroupId,
        CountryDelegationId = countryDelegationId,
        EntityId = "123"
    };

    var requestMock = new Mock<RequestSQL>();
    requestMock.Setup(x => x.Open());
    requestMock.SetupGet(x => x.Id).Returns(requestId);
    var request = requestMock.Object;

    var cgcdMock = new Mock<CampaignGroupCountryDelegationSQL>();
    cgcdMock.Setup(x => x.CancelSoldWithError());
    var cgcd = cgcdMock.Object;

    var requests = new List<RequestSQL> { request }.AsQueryable();
    var cgcds = new List<CampaignGroupCountryDelegationSQL> { cgcd }.AsQueryable();

    var requestDbSetMock = new Mock<DbSet<RequestSQL>>();
    var cgcdDbSetMock = new Mock<DbSet<CampaignGroupCountryDelegationSQL>>();

    SetupQueryableDbSet(requestDbSetMock, requests);
    SetupQueryableDbSet(cgcdDbSetMock, cgcds);

    var contextMock = new Mock<SQLContext>("FakeConnectionString");
    contextMock.Setup(c => c.Requests).Returns(requestDbSetMock.Object);
    contextMock.Setup(c => c.CampaignGroupCountryDelegation).Returns(cgcdDbSetMock.Object);
    contextMock.Setup(c => c.SaveChanges()).Returns(1);

    var repository = new RequestRepository(Mock.Of<IConfiguration>());

    var result = repository.SolveErroredRequest_WithContext(
        contextMock.Object, review, RequestErrorTypeEnum.SoldWithError, "mk");

    // Assert
    cgcdMock.Verify(x => x.CancelSoldWithError(), Times.Once);
    requestMock.Verify(x => x.Open(), Times.Once);
    contextMock.Verify(x => x.SaveChanges(), Times.Once);

    result.Result.Should().BeTrue();
    result.Id.Should().Be("123");
    result.MarketplaceId.Should().Be("mk");
}



private void SetupQueryableDbSet<T>(Mock<DbSet<T>> dbSetMock, IQueryable<T> data) where T : class
{
    dbSetMock.As<IQueryable<T>>().Setup(m => m.Provider).Returns(data.Provider);
    dbSetMock.As<IQueryable<T>>().Setup(m => m.Expression).Returns(data.Expression);
    dbSetMock.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(data.ElementType);
    dbSetMock.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(data.GetEnumerator());
}
