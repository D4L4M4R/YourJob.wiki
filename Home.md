        public List<RequestData> GetErroredRequests(int campaignId, string marketplaceId, string errorType)
        {
            try
            {
                using (var _dbContext = new SQLContext(connectionString))
                {
                    var data = (from req in _dbContext.Requests
                                join c in _dbContext.Campaigns on req.EntityId equals c.Id.ToString()
                                join cg in _dbContext.CampaignGroup.Include(x => x.PricingGroups) on c.CampaignGroup.Id equals cg.Id
                                join cgcd in _dbContext.CampaignGroupCountryDelegation on cg.Id equals cgcd.CampaignGroup.Id
                                join ca in _dbContext.Car on cg.Car.Id equals ca.Id
                                join cd in _dbContext.CountryDelegations on cgcd.CountryDelegation.Id equals cd.Id
                                join mkd in _dbContext.MarketplaceDelegations on cd.MarketplaceDelegation.Id equals mkd.Id
                                where mkd.MarketplaceId == marketplaceId && cgcd.PublicationStatus == errorType //&&
                                //campaignsArray.Contains(c.Id)
                                orderby c.Id descending
                                select new RequestDataReview { 
                                    Request = req,
                                    CampaignGroupCountryDelegation = cgcd,
                            }).AsQueryable();

                    switch (errorType)
                    {
                        case "PublicationError":
                        case "CancelError":
                            data = data.Where(s => s.CampaignGroupCountryDelegation.PublicationStatus == errorType);
                            break;
                        case "SoldWithError":
                            data = data.Where(s => s.CampaignGroupCountryDelegation.SoldWithError);
                            break;
                    }

                    var requestInfo = data.ToList();
                    //TODO: Group by entityId (to have request for the same entity, take the newer)
                }
            }
            catch (Exception ex)
            {

                throw;
            }