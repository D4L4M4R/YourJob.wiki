Por fin!!!

Ahora podríamos hacer un L0 para este método?

public async Task<List<RequestDataReview>> GetErroredRequests_WithContext(SQLContext _dbContext, ErroredRequestsData requestsData)
{
    requestsData.MarketplaceId = "bI9zPY4iQPI=";

    var data = (from req in _dbContext.Requests
                join cd2 in _dbContext.CountryDelegations on req.CountryDelegation.Id equals cd2.Id
                join mkd2 in _dbContext.MarketplaceDelegations on cd2.MarketplaceDelegation.Id equals mkd2.Id
                join c in _dbContext.Campaigns on req.EntityId equals c.Id.ToString()
                join country in _dbContext.Countries on c.Country.Id equals country.Id
                join owner in _dbContext.Owners on country.Owner.Id equals owner.Id
                join cg in _dbContext.CampaignGroup on c.CampaignGroup.Id equals cg.Id
                join cgcd in _dbContext.CampaignGroupCountryDelegation on cg.Id equals cgcd.CampaignGroup.Id
                join ca in _dbContext.Car on cg.Car.Id equals ca.Id
                join cd in _dbContext.CountryDelegations on cgcd.CountryDelegation.Id equals cd.Id
                join mkd in _dbContext.MarketplaceDelegations on cd.MarketplaceDelegation.Id equals mkd.Id
                where
                    mkd.MarketplaceId == requestsData.MarketplaceId
                    && mkd2.MarketplaceId == requestsData.MarketplaceId
                    && requestsData.CampaignsId.Contains(c.Id)
                    && req.EntityType == EntityTypeEnum.Campaign
                && owner.CountryCode == requestsData.CountryCode
                orderby c.Id descending
                select new RequestDataReview
                {
                    CampaignGroupId = cg.Id,
                    CountryDelegationId = cd.Id,
                    RequestId = req.Id,
                    PublicationStatus = cgcd.PublicationStatus,
                    RequestType = req.RequestType,
                    EntityId = req.EntityId,
                    MarketplaceId = mkd.MarketplaceId,
                    Date = req.Date,
                }).AsQueryable();

    switch (requestsData.ErrorType)
    {
        case RequestErrorTypeEnum.PublishingError:
            data = data.Where(s => s.PublicationStatus == requestsData.ErrorType.ToString()
                                    && s.RequestType == RequestTypeEnum.SubmitCampaign);

            break;
        case RequestErrorTypeEnum.CancelError:
            data = data.Where(s => s.PublicationStatus == requestsData.ErrorType.ToString()
                                    && s.RequestType == RequestTypeEnum.CancelCampaign);

            break;
        case RequestErrorTypeEnum.SoldWithError:
            data = data.Where(s => s.SoldWithError
                                    && s.RequestType == RequestTypeEnum.CampaignCloseOperation);
            break;
    }

    var groupedRequest = await data.GroupBy(x => new { x.EntityId, x.MarketplaceId })
                                     .Select(g => g.OrderByDescending(x => x.Date)
                                                    .FirstOrDefault()
                                            )
                                     .ToListAsync();

    return groupedRequest.Select(x => new RequestDataReview
    {
        CampaignGroupId = x.CampaignGroupId,
        CountryDelegationId = x.CountryDelegationId,
        RequestId = x.RequestId,
        PublicationStatus = x.PublicationStatus,
        RequestType = x.RequestType,
        EntityId = x.EntityId,
        MarketplaceId = x.MarketplaceId,
        Date = x.Date,
    }).ToList();
}

Acuérdate de:

    public class RequestDataReview
    {
        public int CampaignGroupId { get; set; }
        public int CountryDelegationId { get; set; }
        public int RequestId { get; set; }
        public string PublicationStatus { get; set; }
        public RequestTypeEnum RequestType { get; set; }
        public bool SoldWithError { get; set; }
        public string EntityId { get; set; }
        public string MarketplaceId { get; set; }
        public DateTime Date { get; set; }
    }