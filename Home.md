                    var requests = _dbContext.Requests
                                        .Include(x => x.CountryDelegation)
                                        .ThenInclude(x => x.MarketplaceDelegation)
                                        .Where(x => x.EntityId == campaignId.ToString() &&
                                                    x.EntityType == EntityTypeEnum.Campaign &&
                                                    x.CountryDelegation.MarketplaceDelegation.MarketplaceId == marketplaceId);



public List<RequestWithPublicationStatus> GetErroredRequests(List<int> campaignIds, string marketplaceId)
{
    using var _dbContext = new SQLContext(connectionString);

    var requests = _dbContext.Requests
        .Include(r => r.CountryDelegation)
            .ThenInclude(cd => cd.MarketplaceDelegation)
        .Include(r => r.EntityType)
        .Include(r => r.RequestType)
        .Where(r => r.EntityType.Id == EntityTypeEnum.Campaign.Id && 
                    r.RequestType.Id == RequestTypeEnum.CancelCampaign.Id && 
                    campaignIds.Contains(int.Parse(r.EntityId)) &&
                    r.CountryDelegation.MarketplaceDelegation.MarketplaceId == marketplaceId)
        .AsNoTracking()
        .ToList();

    // Para cada request, cargar Campaign con CampaignGroup y CGCDs
    var campaignIdsSet = requests.Select(r => int.Parse(r.EntityId)).Distinct().ToList();

    var campaigns = _dbContext.Campaigns
        .Where(c => campaignIdsSet.Contains(c.Id))
        .Include(c => c.CampaignGroup)
            .ThenInclude(cg => cg.CampaignGroupCountryDelegations)
        .AsNoTracking()
        .ToList();

    var result = new List<RequestWithPublicationStatus>();

    foreach (var request in requests)
    {
        var campaignId = int.Parse(request.EntityId);
        var campaign = campaigns.FirstOrDefault(c => c.Id == campaignId);
        if (campaign == null) continue;

        var cgcd = campaign.CampaignGroup.CampaignGroupCountryDelegations
            .FirstOrDefault(cgcd =>
                cgcd.CountryDelegation.Id == request.CountryDelegation.Id &&
                cgcd.MarketplaceDelegation.MarketplaceId == marketplaceId);

        if (cgcd != null &&
            (cgcd.PublicationStatus == PublicationStatusEnum.CancelError.Code || cgcd.SoldWithError))
        {
            result.Add(new RequestWithPublicationStatus
            {
                RequestId = request.Id,
                Date = request.Date,
                EntityId = request.EntityId,
                CampaignGroupId = campaign.CampaignGroup.Id,
                CountryDelegationId = request.CountryDelegation.Id,
                MarketplaceId = marketplaceId,
                PublicationStatus = cgcd.PublicationStatus
            });
        }
    }

    return result;
}
