var mockRequest = new Mock<RequestSQL>();
mockRequest.SetupGet(x => x.Id).Returns(1);
mockRequest.Setup(x => x.Open());

var mockCgcd = new Mock<CampaignGroupCountryDelegationSQL>();
mockCgcd.SetupGet(x => x.CampaignGroup).Returns(new CampaignGroupSQL { Id = 100 });
mockCgcd.SetupGet(x => x.CountryDelegation).Returns(new CountryDelegationSQL { Id = 200 });
mockCgcd.Setup(x => x.CancelSoldWithError());

var mockRequests = TestDbSetHelper.CreateMockDbSet(mockRequest.Object);
var mockCgcds = TestDbSetHelper.CreateMockDbSet(mockCgcd.Object);

var review = new RequestDataReview
{
    CampaignGroupId = 100,
    CountryDelegationId = 200,
    RequestId = 1,
    EntityId = "123"
};

var context = new Mock<SQLContext>("FakeConnectionString");
context.Setup(c => c.Requests).Returns(mockRequests.Object);
context.Setup(c => c.CampaignGroupCountryDelegation).Returns(mockCgcds.Object);
context.Setup(c => c.SaveChanges()).Returns(1);

var result = _requestRepository.Object.SolveErroredRequest_WithContext(
    context.Object, review, RequestErrorTypeEnum.SoldWithError, "mk");

mockRequest.Verify(x => x.Open(), Times.Once);
mockCgcd.Verify(x => x.CancelSoldWithError(), Times.Once);

result.Result.Should().BeTrue();
