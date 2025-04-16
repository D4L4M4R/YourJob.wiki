[Fact]
public void SolveErroredRequest_WithContext_ShouldCall_CancelSoldWithError_And_Open()
{
    // Arrange
    var context = new Mock<SQLContext>("FakeConnectionString");
    context.Setup(c => c.Attach(It.IsAny<object>()));
    context.Setup(c => c.SaveChanges()).Returns(1);

    var mockRequest = new Mock<RequestSQL>();
    mockRequest.Setup(x => x.Open());
    mockRequest.SetupGet(x => x.EntityId).Returns("123");

    var mockCgcd = new Mock<CampaignGroupCountryDelegationSQL>();
    mockCgcd.Setup(x => x.CancelSoldWithError());

    var review = new RequestDataReview
    {
        Request = mockRequest.Object,
        CampaignGroupCountryDelegation = mockCgcd.Object
    };

    var errorType = RequestErrorTypeEnum.SoldWithError;
    var marketplaceId = "mk";

    // Act
    var result = _requestRepository.Object.SolveErroredRequest_WithContext(
        context.Object, review, errorType, marketplaceId);

    // Assert
    mockCgcd.Verify(x => x.CancelSoldWithError(), Times.Once);
    mockRequest.Verify(x => x.Open(), Times.Once);
    context.Verify(x => x.SaveChanges(), Times.Once);

    result.Result.Should().BeTrue();
    result.MarketplaceId.Should().Be(marketplaceId);
    result.Id.Should().Be("123");
}
