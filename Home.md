var erroredRequests = new List<RequestWithPublicationStatus>();
using (var _dbContext = new SQLContext(connectionString))
{
    erroredRequests = (from request in _dbContext.Requests
                       join countryDelegation in _dbContext.CountryDelegations
                           on request.CountryDelegation.Id equals countryDelegation.Id
                       join marketplaceDelegation in _dbContext.MarketplaceDelegations
                           on countryDelegation.MarketplaceDelegation.Id equals marketplaceDelegation.Id
                       join campaign in _dbContext.Campaigns
                           on request.EntityId equals campaign.Id.ToString()
                       join campaignGroup in _dbContext.CampaignGroup
                           on new { campaign.CampaignGroup.Id, campaign.Owner.Id }
                           equals new { campaignGroup.Id, campaignGroup.Owner.Id }
                       join campaignGroupCountryDelegation in _dbContext.CampaignGroupCountryDelegation
                           on new { CountryDelegationId = countryDelegation.Id, CampaignGroupId = campaignGroup.Id }
                           equals new { campaignGroupCountryDelegation.CountryDelegation.Id, campaignGroupCountryDelegation.CampaignGroup.Id }
                       where request.EntityId == campaignId.ToString()
                             && request.EntityType.Id == 1
                             && request.RequestType.Id == 33
                             && marketplaceDelegation.MarketplaceId == marketplaceId
                             && (campaignGroupCountryDelegation.PublicationStatus == statusToFind 
                                 || campaignGroupCountryDelegation.SoldWithError)
                       select new RequestWithPublicationStatus
                       {
                           RequestId = request.Id,
                           Date = request.Date,
                           EntityId = request.EntityId,
                           CampaignGroupId = campaignGroup.Id,
                           CountryDelegationId = countryDelegation.Id,
                           MarketplaceId = marketplaceDelegation.MarketplaceId,
                           PublicationStatus = campaignGroupCountryDelegation.PublicationStatus
                       }).AsNoTracking().ToList();
}


![image](https://github.com/user-attachments/assets/fb01ebb2-c360-4ebf-b725-847c28dc032f)
