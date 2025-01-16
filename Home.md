  getMarkeplacePrices(marketplaceId: string): CampaignMarketplaceDetail | undefined {
    return this.marketplacesPricesConfig.find(mk =>
      mk.marketplaceId == marketplaceId
    );
    
    
    .map(mk => {
      mk.pricings = mk.leaseGlobalInfoChecked ? [] : mk.pricings;
      mk.loanPrices = mk.loanGlobalInfoChecked ? [] : mk.loanPrices;
      mk.salePrices = mk.saleGlobalInfoChecked ? [] : mk.salePrices;

      return mk;
    });
  }

  getAllMarkeplacePrices(): CampaignMarketplaceDetail[] {
    return this.marketplacesPricesConfig.map(mk => {
      mk.pricings = mk.leaseGlobalInfoChecked ? [] : mk.pricings;
      mk.loanPrices = mk.loanGlobalInfoChecked ? [] : mk.loanPrices;
      mk.salePrices = mk.saleGlobalInfoChecked ? [] : mk.salePrices;

      return mk;
    });
  }