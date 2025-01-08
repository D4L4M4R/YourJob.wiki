      this.campaignDetail.secondaryMarketplaces = [{
        marketplaceId: 'CMS'
      }];

this.campaignDetail.campaignMarketplaces --> CampaignMarketplaceDetail[]

export class CampaignMarketplaceDetail {
  marketplaceId: string | undefined
  status: string | undefined
  publicationDate: any | undefined
  cancelDate: any | undefined
  errorDetail: string | undefined
  externalId: any | undefined
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: any[] | undefined
  availableFinanceModes: string[] | undefined
}