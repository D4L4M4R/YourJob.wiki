        [Fact]
        public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
        {
            // Arrange
            var context = new Mock<SQLContext>("FakeConnectionString");
            var request = new Mock<RequestDataReview>();
            var cgcd = new Mock<CampaignGroupCountryDelegationSQL>();
            string marketplaceId = "mk";

            RequestErrorTypeEnum errorType = RequestErrorTypeEnum.SoldWithError;

            // Act
            var result = _requestRepository.Object.SolveErroredRequest_WithContext(context.Object, request.Object, errorType, marketplaceId);

            // Assert
            cgcd.Verify(x => x.CancelSoldWithError(), Times.Once);
            request.Verify(x => x.Request.Open(), Times.Once);

            result.Result.Should().BeTrue();
            result.MarketplaceId.Should().Be(marketplaceId);
        }

    public class RequestDataReview
    {
        public RequestSQL Request { get; set; }
        public CampaignGroupCountryDelegationSQL CampaignGroupCountryDelegation { get; set; }
    }