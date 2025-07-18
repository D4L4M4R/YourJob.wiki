internal protected virtual void FillMarketplacePricings(List<CreateMarketplacePricesCommand> mkPricingsCommands, Campaign campaignCosmos)
{
    foreach (var mkPricings in mkPricingsCommands)
    {
        var upsertingCampaignMarketplace = new RepositoryCosmosDB.Models.CampaignMarketplace()
        {
            MarketplaceId = mkPricings.MarketplaceId,
            Pricings = _mapper.Map<List<RepositoryCosmosDB.Models.Pricing>>(mkPricings.PricingsModel),
            SalePrices = _mapper.Map<List<RepositoryCosmosDB.Models.SalePrice>>(mkPricings.SalePriceModel),
            LoanPrices = _mapper.Map<List<RepositoryCosmosDB.Models.LoanPrice>>(mkPricings.LoanPriceModel),
            AvailableFinanceModes = mkPricings.AvailableFinanceModes
        };

        if (campaignCosmos.CampaignMarketplaces == null)
        {
            campaignCosmos.CampaignMarketplaces = new List<RepositoryCosmosDB.Models.CampaignMarketplace> { upsertingCampaignMarketplace };
        }
        else
        {
            var campaignMarketplaceToUpdate = campaignCosmos.CampaignMarketplaces
                .SingleOrDefault(x => x.MarketplaceId == mkPricings.MarketplaceId);

            if (campaignMarketplaceToUpdate == null)
            {
                campaignCosmos.CampaignMarketplaces.Add(upsertingCampaignMarketplace);
            }
            else
            {
                campaignMarketplaceToUpdate.MarketplaceId = upsertingCampaignMarketplace.MarketplaceId;
                campaignMarketplaceToUpdate.Pricings = upsertingCampaignMarketplace.Pricings;
                campaignMarketplaceToUpdate.SalePrices = upsertingCampaignMarketplace.SalePrices;
                campaignMarketplaceToUpdate.LoanPrices = upsertingCampaignMarketplace.LoanPrices;
                campaignMarketplaceToUpdate.AvailableFinanceModes = upsertingCampaignMarketplace.AvailableFinanceModes;
            }
        }
    }
}


if (campaignCreateCommand.MkPricingsCommand?.Any() ?? false)
{
    FillMarketplacePricings(campaignCreateCommand.MkPricingsCommand, campaignCosmos);
}
