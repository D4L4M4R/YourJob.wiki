public class FakeCampaignGroupCountryDelegation : CampaignGroupCountryDelegationSQL
{
    public bool CancelCalled { get; private set; }
    public bool CorrectCalled { get; private set; }

    public override void CancelSoldWithError()
    {
        CancelCalled = true;
    }

    public override void CorrectPublishingError()
    {
        CorrectCalled = true;
    }
}


[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var mockRepo = new Mock<RequestRepository>(_configuration) { CallBase = true };

    var cgcd = new FakeCampaignGroupCountryDelegation(); // 👈 usamos la clase fake

    var requestMock = new Mock<RequestSQL>();
    requestMock.Setup(x => x.Open());

    var review = new RequestDataReview
    {
        CampaignGroupId = 1,
        CountryDelegationId = 2,
        RequestId = 3,
        EntityId = "123"
    };

    var mockContext = new Mock<SQLContext>("FakeConnectionString");
    mockContext.Setup(x => x.SaveChanges()).Returns(1);

    mockRepo.Setup(x => x.GetCampaignGroupCountryDelegationSQLFromDatabase(mockContext.Object, 1, 2))
            .Returns(cgcd);

    mockRepo.Setup(x => x.GetRequestSQLFromDatabase(mockContext.Object, 3))
            .Returns(requestMock.Object);

    // Act
    var result = mockRepo.Object.SolveErroredRequest_WithContext(
        mockContext.Object, review, RequestErrorTypeEnum.SoldWithError, "mk"
    );

    // Assert
    Assert.True(cgcd.CancelCalled); // 👈 verificación
    requestMock.Verify(x => x.Open(), Times.Once);
    mockContext.Verify(x => x.SaveChanges(), Times.Once);

    result.Result.Should().BeTrue();
    result.MarketplaceId.Should().Be("mk");
    result.Id.Should().Be("123");
}
