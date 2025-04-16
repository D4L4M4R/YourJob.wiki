var fixture = new Fixture();
fixture.Customize<RequestSQL>(c => c.OmitAutoProperties());
var mockCgcd = new Mock<CampaignGroupCountryDelegationSQL>();
mockCgcd.Setup(x => x.CancelSoldWithError());

var review = fixture.Build<RequestDataReview>()
    .With(r => r.CampaignGroupCountryDelegation, mockCgcd.Object)
    .Create();



[Fact]
public void SolveErroredRequest_WithContext_ShouldCallCancelSoldWithError_WhenSoldWithError()
{
    // Arrange
    var fixture = new Fixture();
    fixture.Customize(new AutoMoqCustomization { ConfigureMembers = true });

    var mockContext = new Mock<SQLContext>("FakeConnectionString");
    mockContext.Setup(c => c.Attach(It.IsAny<object>()));
    mockContext.Setup(c => c.SaveChanges()).Returns(1);

    var mockCgcd = new Mock<CampaignGroupCountryDelegationSQL>();
    mockCgcd.Setup(x => x.CancelSoldWithError());

    var mockRequest = new Mock<RequestSQL>();
    mockRequest.Setup(x => x.Open());
    mockRequest.SetupGet(x => x.EntityId).Returns("123");

    var review = fixture.Build<RequestDataReview>()
        .With(x => x.CampaignGroupCountryDelegation, mockCgcd.Object)
        .With(x => x.Request, mockRequest.Object)
        .Create();

    var errorType = RequestErrorTypeEnum.SoldWithError;
    var marketplaceId = "mk";

    // Act
    var result = _requestRepository.Object.SolveErroredRequest_WithContext(
        mockContext.Object, review, errorType, marketplaceId);

    // Assert
    mockCgcd.Verify(x => x.CancelSoldWithError(), Times.Once);
    mockRequest.Verify(x => x.Open(), Times.Once);
    mockContext.Verify(x => x.SaveChanges(), Times.Once);

    result.Result.Should().BeTrue();
    result.MarketplaceId.Should().Be(marketplaceId);
    result.Id.Should().Be("123");
}
