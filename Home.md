[Fact]
public void ApplyFiltersAndGroup_ShouldReturnCorrectlyGroupedRequests()
{
    // Arrange
    var fixture = new Fixture();
    var errorType = RequestErrorTypeEnum.SoldWithError;

    var requestList = new List<RequestDataReview>
    {
        new RequestDataReview
        {
            EntityId = "1",
            MarketplaceId = "mk1",
            SoldWithError = true,
            RequestType = RequestTypeEnum.CampaignCloseOperation,
            Date = DateTime.Now.AddDays(-1)
        },
        new RequestDataReview
        {
            EntityId = "1",
            MarketplaceId = "mk1",
            SoldWithError = true,
            RequestType = RequestTypeEnum.CampaignCloseOperation,
            Date = DateTime.Now
        },
        new RequestDataReview
        {
            EntityId = "2",
            MarketplaceId = "mk2",
            SoldWithError = false,
            RequestType = RequestTypeEnum.CampaignCloseOperation,
            Date = DateTime.Now
        }
    }.AsQueryable();

    var requestData = new ErroredRequestsData
    {
        ErrorType = errorType
    };

    var repo = new RequestRepository(Mock.Of<IConfiguration>());

    // Act
    var result = repo.ApplyFiltersAndGroup(requestList, requestData).ToList();

    // Assert
    result.Should().HaveCount(1);
    result.First().EntityId.Should().Be("1");
    result.First().Date.Should().BeCloseTo(DateTime.Now, TimeSpan.FromSeconds(1));
}
