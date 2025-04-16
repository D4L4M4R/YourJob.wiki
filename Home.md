Vale, y si hago esto, el test se simplifica?

public CampaignErroredResultData SolveErroredRequest_WithContext(SQLContext _dbContext, RequestDataReview requestDataReview, RequestErrorTypeEnum errorType, string marketplaceId)
{
    var cgcd = GetCampaignGroupCountryDelegationSQLFromDatabase(_dbContext, requestDataReview.CampaignGroupId, requestDataReview.CountryDelegationId);

    if (cgcd is null)
        throw new InvalidOperationException($"Entity CampaignGroupCountryDelegation with CampaignGroupId={requestDataReview.CampaignGroupId} && CountryDelegationId={requestDataReview.CountryDelegationId} not found.");

    var req = GetRequestSQLFromDatabase(_dbContext, requestDataReview.RequestId);

    if (req is null)
        throw new InvalidOperationException($"Entity Requests with Id={requestDataReview.RequestId} not found.");

    switch (errorType)
    {
        case RequestErrorTypeEnum.PublishingError:
            cgcd.CorrectPublishingError();
            break;

        case RequestErrorTypeEnum.SoldWithError:
            cgcd.CancelSoldWithError();
            break;
        case RequestErrorTypeEnum.CancelError:
        default:
            break;
    }

    req.Open();

    _dbContext.SaveChanges();

    return new CampaignErroredResultData
    {
        Id = requestDataReview?.EntityId,
        MarketplaceId = marketplaceId,
        Result = true,
        Error = string.Empty
    };
}

private CampaignGroupCountryDelegationSQL GetCampaignGroupCountryDelegationSQLFromDatabase(SQLContext _dbContext, int campaignGroupId, int countryDelegationId)
{
    return _dbContext.CampaignGroupCountryDelegation.SingleOrDefault(x =>
                                                            x.CampaignGroup.Id == campaignGroupId &&
                                                            x.CountryDelegation.Id == countryDelegationId);
}

private RequestSQL GetRequestSQLFromDatabase(SQLContext _dbContext, int requestId)
{
    return _dbContext.Requests.SingleOrDefault(x => x.Id == requestId);
}

Cómo mockeo los métodos GetCampaignGroupCountryDelegationSQLFromDatabase y GetRequestSQLFromDatabase?