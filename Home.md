var erroredRequests = await (from request in _dbContext.Requests
                             where request.EntityId == campaignId.ToString()
                                   && request.EntityType.Id == 1
                                   && request.RequestType.Id == 33
                                   && request.CountryDelegation.MarketplaceDelegation.MarketplaceId == marketplaceId
                             let campaign = _dbContext.Campaigns.FirstOrDefault(c => c.Id.ToString() == request.EntityId)
                             where campaign != null
                             let campaignGroup = campaign.CampaignGroup
                             let cgcd = campaignGroup.CampaignGroupCountryDelegations
                                         .FirstOrDefault(x => x.CountryDelegation.Id == request.CountryDelegation.Id)
                             where cgcd != null &&
                                   (cgcd.PublicationStatus == statusToFind || cgcd.SoldWithError)
                             select new RequestWithPublicationStatus
                             {
                                 RequestId = request.Id,
                                 Date = request.Date,
                                 EntityId = request.EntityId,
                                 CampaignGroupId = campaignGroup.Id,
                                 CountryDelegationId = request.CountryDelegation.Id,
                                 MarketplaceId = request.CountryDelegation.MarketplaceDelegation.MarketplaceId,
                                 PublicationStatus = cgcd.PublicationStatus
                             }).AsNoTracking().ToListAsync();
