[Fact]
public void SolveErroredRequest_WithContext_ShouldCall_CancelSoldWithError()
{
    // Arrange
    var context = new Mock<SQLContext>("FakeConnectionString");
    context.Setup(c => c.Attach(It.IsAny<object>()));
    context.Setup(c => c.SaveChanges()).Returns(1);

    var mockRequest = new Mock<RequestSQL>();
    mockRequest.Setup(x => x.Open());
    mockRequest.SetupGet(x => x.EntityId).Returns("123");

    var cgcd = new TestCampaignGroupCountryDelegationSQL();

    var review = new RequestDataReview
    {
        Request = mockRequest.Object,
        CampaignGroupCountryDelegation = cgcd
    };

    var result = _requestRepository.Object.SolveErroredRequest_WithContext(
        context.Object, review, RequestErrorTypeEnum.SoldWithError, "mk");

    // Assert
    Assert.True(cgcd.CancelCalled);
    mockRequest.Verify(x => x.Open(), Times.Once);
    context.Verify(c => c.SaveChanges(), Times.Once);
    result.Result.Should().BeTrue();
}
