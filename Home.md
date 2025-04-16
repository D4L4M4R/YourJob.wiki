[Fact]
public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
{
    // Arrange
    var fixture = new Fixture();

    // Creamos el request
    var request = fixture.Build<RequestSQL>()
        .With(r => r.Id, 1)
        .Create();

    // Creamos el CampaignGroup y CountryDelegation
    var campaignGroup = fixture.Build<CampaignGroupSQL>()
        .With(cg => cg.Id, 100)
        .Create();

    var countryDelegation = fixture.Build<CountryDelegationSQL>()
        .With(cd => cd.Id, 200)
        .Create();

    // Creamos el CampaignGroupCountryDelegation y le inyectamos las dependencias
    var cgcd = fixture.Build<CampaignGroupCountryDelegationSQL>()
        .With(x => x.CampaignGroup, campaignGroup)
        .With(x => x.CountryDelegation, countryDelegation)
        .Create();

    var review = new RequestDataReview
    {
        CampaignGroupId = 100,
        CountryDelegationId = 200,
        RequestId = 1,
        EntityId = "123"
    };

    // Creamos los DbSets simulados
    var mockRequests = TestDbSetHelper.CreateMockDbSet(request);
    var mockCgcd = TestDbSetHelper.CreateMockDbSet(cgcd);

    // Simulamos el contexto
    var context = new Mock<SQLContext>("FakeConnectionString");
    context.Setup(c => c.Requests).Returns(mockRequests.Object);
    context.Setup(c => c.CampaignGroupCountryDelegation).Returns(mockCgcd.Object);
    context.Setup(c => c.SaveChanges()).Returns(1);

    var result = _requestRepository.Object.SolveErroredRequest_WithContext(
        context.Object, review, RequestErrorTypeEnum.SoldWithError, "mk");

    // Assert
    result.Result.Should().BeTrue();
    result.Id.Should().Be("123");
    result.MarketplaceId.Should().Be("mk");
}

fixture.Behaviors.Add(new OmitOnRecursionBehavior());
