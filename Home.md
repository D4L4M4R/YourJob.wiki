private transformMarketplace(mk: CampaignMarketplaceDetail): CampaignMarketplaceDetail {
  return {
    ...mk,
    pricings: mk.leaseGlobalInfoChecked ? [] : mk.pricings,
    loanPrices: mk.loanGlobalInfoChecked ? [] : mk.loanPrices,
    salePrices: mk.saleGlobalInfoChecked ? [] : mk.salePrices
  };
}

getAllMarkeplacePrices(): CampaignMarketplaceDetail[] {
  return this.marketplacesPricesConfig.map(mk => this.transformMarketplace(mk));
}

getMarkeplacePrices(marketplaceId: string): CampaignMarketplaceDetail | undefined {
  const found = this.marketplacesPricesConfig.find(mk => mk.marketplaceId === marketplaceId);
  return found ? this.transformMarketplace(found) : undefined;
}