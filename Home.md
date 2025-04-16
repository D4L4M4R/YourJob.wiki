// Producción
public async Task<List<RequestDataReview>> GetErroredRequests_WithContext(SQLContext _dbContext, ErroredRequestsData requestsData)
{
    var data = GetRawRequestData(_dbContext, requestsData);
    return await FilterAndProjectAsync(data, requestsData);
}

// Nuevo método extraíble
internal IQueryable<RequestDataReview> GetRawRequestData(SQLContext db, ErroredRequestsData requestData)
{
    return from req in db.Requests
           join cd2 in db.CountryDelegations on req.CountryDelegation.Id equals cd2.Id
           join mkd2 in db.MarketplaceDelegations on cd2.MarketplaceDelegation.Id equals mkd2.Id
           join c in db.Campaigns on req.EntityId equals c.Id.ToString()
           join country in db.Countries on c.Country.Id equals country.Id
           join owner in db.Owners on country.Owner.Id equals owner.Id
           join cg in db.CampaignGroup on c.CampaignGroup.Id equals cg.Id
           join cgcd in db.CampaignGroupCountryDelegation on cg.Id equals cgcd.CampaignGroup.Id
           join ca in db.Car on cg.Car.Id equals ca.Id
           join cd in db.CountryDelegations on cgcd.CountryDelegation.Id equals cd.Id
           join mkd in db.MarketplaceDelegations on cd.MarketplaceDelegation.Id equals mkd.Id
           where
               mkd.MarketplaceId == requestData.MarketplaceId &&
               mkd2.MarketplaceId == requestData.MarketplaceId &&
               requestData.CampaignsId.Contains(c.Id) &&
               req.EntityType == EntityTypeEnum.Campaign &&
               owner.CountryCode == requestData.CountryCode
           orderby c.Id descending
           select new RequestDataReview
           {
               CampaignGroupId = cg.Id,
               CountryDelegationId = cd.Id,
               RequestId = req.Id,
               PublicationStatus = cgcd.PublicationStatus,
               RequestType = req.RequestType,
               SoldWithError = cgcd.SoldWithError,
               EntityId = req.EntityId,
               MarketplaceId = mkd.MarketplaceId,
               Date = req.Date,
           };
}

// Este método usa la lógica que ya testeaste
internal async Task<List<RequestDataReview>> FilterAndProjectAsync(IQueryable<RequestDataReview> data, ErroredRequestsData requestData)
{
    var filtered = ApplyErrorTypeFilterAndGroup(data, requestData);
    return await Task.FromResult(filtered.ToList()); // simulamos async
}




[Fact]
public async Task GetErroredRequests_WithContext_ShouldReturnFilteredGroupedAndProjected()
{
    // Arrange
    var fixture = new Fixture();

    var now = DateTime.UtcNow;

    var rawData = new List<RequestDataReview>
    {
        new RequestDataReview
        {
            EntityId = "1",
            MarketplaceId = "M1",
            PublicationStatus = "PublishingError",
            RequestType = RequestTypeEnum.SubmitCampaign,
            SoldWithError = false,
            Date = now.AddMinutes(-5),
            CampaignGroupId = 1,
            CountryDelegationId = 2,
            RequestId = 123
        },
        new RequestDataReview
        {
            EntityId = "1",
            MarketplaceId = "M1",
            PublicationStatus = "PublishingError",
            RequestType = RequestTypeEnum.SubmitCampaign,
            SoldWithError = false,
            Date = now,
            CampaignGroupId = 1,
            CountryDelegationId = 2,
            RequestId = 124
        }
    }.AsQueryable();

    var repo = new RequestRepository(Mock.Of<IConfiguration>());
    var requestData = new ErroredRequestsData
    {
        ErrorType = RequestErrorTypeEnum.PublishingError
    };

    // Act
    var result = await repo.FilterAndProjectAsync(rawData, requestData);

    // Assert
    result.Should().HaveCount(1);
    result[0].RequestId.Should().Be(124); // el más reciente
    result[0].EntityId.Should().Be("1");
}
