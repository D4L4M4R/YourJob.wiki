[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var review = new RequestDataReview
    {
        RequestId = 1,
        CampaignGroupId = 2,
        CountryDelegationId = 3,
        EntityId = "123"
    };

    var request = new TestRequestSQL();
    var cgcd = new TestCampaignGroupCountryDelegationSQL();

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

    // Act
    var result = repository.SolveErroredRequest_WithContext(
        contextMock.Object, review, RequestErrorTypeEnum.SoldWithError, "mk");

    // Assert
    Assert.True(cgcd.CancelCalled);
    Assert.True(request.OpenCalled);
    contextMock.Verify(x => x.SaveChanges(), Times.Once);
    result.Result.Should().BeTrue();
    result.Id.Should().Be("123");
    result.MarketplaceId.Should().Be("mk");
}



public class TestCampaignGroupCountryDelegationSQL : CampaignGroupCountryDelegationSQL
{
    public bool CancelCalled { get; private set; }

    public override void CancelSoldWithError()
    {
        CancelCalled = true;
    }
}

public class TestRequestSQL : RequestSQL
{
    public bool OpenCalled { get; private set; }

    public override void Open()
    {
        OpenCalled = true;
    }
}


private void SetupQueryableDbSet<T>(Mock<DbSet<T>> dbSetMock, IQueryable<T> data) where T : class
{
    dbSetMock.As<IQueryable<T>>().Setup(m => m.Provider).Returns(data.Provider);
    dbSetMock.As<IQueryable<T>>().Setup(m => m.Expression).Returns(data.Expression);
    dbSetMock.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(data.ElementType);
    dbSetMock.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(data.GetEnumerator());
}
