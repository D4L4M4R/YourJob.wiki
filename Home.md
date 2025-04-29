tengo esto en Angular:

this.campaignDetail?.campaignMarketplaces que es de este tipo:

CampaignMarketplaceDetail[] | undefined

que es de este tipo:

export class CampaignMarketplaceDetail {
  marketplaceId: string | undefined
  status: string | undefined
  publicationDate: any | undefined
  cancelDate: any | undefined
  errorDetail: string | undefined
  externalId: any | undefined
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: LoanDetail[] | undefined
  images: ImageDetail[] | undefined;
  availableFinanceModes: string[] | undefined;
  metadata: CustomAttributeDetail[] | undefined;
}

cómo puedo comprobar y asignar a una variable si algún elemento de this.campaignDetail?.campaignMarketplaces tiene como status "PublishingError"?