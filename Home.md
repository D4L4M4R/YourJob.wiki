internal IQueryable<RequestDataReview> ApplyFiltersAndGroup(IQueryable<RequestDataReview> data, ErroredRequestsData requestData)
{
    switch (requestData.ErrorType)
    {
        case RequestErrorTypeEnum.PublishingError:
            data = data.Where(s => s.PublicationStatus == requestData.ErrorType.ToString()
                                    && s.RequestType == RequestTypeEnum.SubmitCampaign);
            break;
        case RequestErrorTypeEnum.CancelError:
            data = data.Where(s => s.PublicationStatus == requestData.ErrorType.ToString()
                                    && s.RequestType == RequestTypeEnum.CancelCampaign);
            break;
        case RequestErrorTypeEnum.SoldWithError:
            data = data.Where(s => s.SoldWithError
                                    && s.RequestType == RequestTypeEnum.CampaignCloseOperation);
            break;
    }

    return data.GroupBy(x => new { x.EntityId, x.MarketplaceId })
               .Select(g => g.OrderByDescending(x => x.Date).FirstOrDefault())
               .AsQueryable();
}
