Tengo esto en un servicio de Angular:

private marketplacesPricesConfig: CampaignMarketplaceDetailConfig[] = [];

  setAllMarketplacePrices(campaignMarketplacesDetails: CampaignMarketplaceDetail[] | undefined): void {
    if (campaignMarketplacesDetails)
      this.marketplacesPricesConfig = campaignMarketplacesDetails.map(detail => ({
        ...detail,
        leaseAvailableChecked: false,
        loanAvailableChecked: false,
        saleAvailableChecked: false,
        leaseGlobalInfoChecked: false,
        loanGlobalInfoChecked: false,
        saleGlobalInfoChecked: false
      }));
  }

Esta es la entidad que usa:  

export class CampaignMarketplaceDetailConfig extends CampaignMarketplaceDetail {
    leaseAvailableChecked: boolean = false
    loanAvailableChecked: boolean = false
    saleAvailableChecked: boolean = false
    leaseGlobalInfoChecked: boolean = true
    loanGlobalInfoChecked: boolean = true
    saleGlobalInfoChecked: boolean = true
}

Si cambio el método setAllMarketplacePrices por esto:

  setAllMarketplacePrices(campaignMarketplacesDetails: CampaignMarketplaceDetail[] | undefined): void {
    if (campaignMarketplacesDetails)
      this.marketplacesPricesConfig = campaignMarketplacesDetails.map(detail => ({
        ...detail,
        leaseAvailableChecked: (detail && detail.pricings && detail.pricings.length > 0),
        loanAvailableChecked: false,
        saleAvailableChecked: false,
        leaseGlobalInfoChecked: false,
        loanGlobalInfoChecked: false,
        saleGlobalInfoChecked: false
      }));
  }
  
  
Me dice este error:

Type '{ leaseAvailableChecked: boolean | undefined; loanAvailableChecked: false; saleAvailableChecked: false; leaseGlobalInfoChecked: false; loanGlobalInfoChecked: false; saleGlobalInfoChecked: false; ... 9 more ...; availableFinanceModes: string[] | undefined; }[]' is not assignable to type 'CampaignMarketplaceDetailConfig[]'.
  Type '{ leaseAvailableChecked: boolean | undefined; loanAvailableChecked: false; saleAvailableChecked: false; leaseGlobalInfoChecked: false; loanGlobalInfoChecked: false; saleGlobalInfoChecked: false; ... 9 more ...; availableFinanceModes: string[] | undefined; }' is not assignable to type 'CampaignMarketplaceDetailConfig'.
    Types of property 'leaseAvailableChecked' are incompatible.
      Type 'boolean | undefined' is not assignable to type 'boolean'.
        Type 'undefined' is not assignable to type 'boolean'.ts(2322)