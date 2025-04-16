public class FakeSQLContext : SQLContext
{
    private readonly IQueryable<CampaignGroupCountryDelegationSQL> _cgcdData;
    private readonly IQueryable<RequestSQL> _requestData;

    public FakeSQLContext(IQueryable<CampaignGroupCountryDelegationSQL> cgcdData, IQueryable<RequestSQL> requestData)
        : base("FakeConnectionString")
    {
        _cgcdData = cgcdData;
        _requestData = requestData;
    }

    public override DbSet<CampaignGroupCountryDelegationSQL> CampaignGroupCountryDelegation =>
        _cgcdData.BuildMockDbSet().Object;

    public override DbSet<RequestSQL> Requests =>
        _requestData.BuildMockDbSet().Object;
}






var request = new TestRequestSQL(); // hereda de RequestSQL, con Open virtual override
var cgcd = new TestCampaignGroupCountryDelegationSQL(); // hereda de CampaignGroupCountryDelegationSQL

var requests = new List<RequestSQL> { request }.AsQueryable();
var cgcds = new List<CampaignGroupCountryDelegationSQL> { cgcd }.AsQueryable();

var fakeContext = new FakeSQLContext(cgcds, requests);

var repository = new RequestRepository(Mock.Of<IConfiguration>());

var review = new RequestDataReview
{
    RequestId = request.Id,
    CampaignGroupId = cgcd.CampaignGroup.Id,
    CountryDelegationId = cgcd.CountryDelegation.Id,
    EntityId = "123"
};

var result = repository.SolveErroredRequest_WithContext(
    fakeContext, review, RequestErrorTypeEnum.SoldWithError, "mk");

Assert.True(result.Result);








public static class DbSetMocking
{
    public static Mock<DbSet<T>> BuildMockDbSet<T>(this IQueryable<T> data) where T : class
    {
        var mockSet = new Mock<DbSet<T>>();
        mockSet.As<IQueryable<T>>().Setup(m => m.Provider).Returns(data.Provider);
        mockSet.As<IQueryable<T>>().Setup(m => m.Expression).Returns(data.Expression);
        mockSet.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(data.ElementType);
        mockSet.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(() => data.GetEnumerator());
        return mockSet;
    }
}
