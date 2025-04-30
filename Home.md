Por qué si tengo esto:

export class CampaignEdit extends CampaignBase {
  constructor(
    public countrySource: string,
    campaignId: string,
    launchDate: string,
    dueDate: string,
    draft: boolean,
    location: string,
    public i18NItems: I18Nitem[],
    partnerBrand: string | undefined,
    partnerLogo: string | undefined,
    currency: string,
    vat: number,
    firstRegistrationDate: string | undefined,
    mileage: number,
    mileageUnitOfMeasure: string,
    previousOwnerCount: number | undefined,
    yearFirstRegistration: string | undefined,
    conditionType: string,
    subconditionType: string,
    category: string | undefined) {
    super(campaignId, launchDate, dueDate, draft, location, partnerBrand, partnerLogo,
      currency, vat, firstRegistrationDate, mileage, mileageUnitOfMeasure, previousOwnerCount,
      yearFirstRegistration, conditionType, subconditionType, category);
  }
}

export class I18Nitem extends I18NitemBase {
  constructor(
    type: string,
    locale: string,
    services: string[] | undefined,
    legalNotice: string | undefined,
    description: string,
    title: string,
    conditionNote: string | undefined,
    public car: Car) {
    super(type, locale, services, legalNotice, description, title, conditionNote)
  }
}

export class Car extends CarBase {
}

Y yo quiero añadir la clase CampaignCreation que herede de CampaignEdit y tenga las propiedades que me faltan, si hago esto:

export class CampaignCreation extends CampaignEdit {
  constructor(
    public asin: any | undefined,
    public actualStock: number | undefined,
    public actualCountryStock: number | undefined,
    public marketplaceId: string | undefined,
    public secondaryMarketplaces: string[] | undefined,
    public pricings: PricingDetail[] | undefined,
    public salePrices: SalePriceDetail[] | undefined,
    public loanPrices: LoanDetail[] | undefined,
    public initialStock: number | undefined,
    public defaultPricingId: string | undefined,
    public warrantyDuration: any | undefined,
    public warrantyDurationUnitOfMeasure: any | undefined,
    countrySource: string,
    campaignId: string,
    launchDate: string,
    dueDate: string,
    draft: boolean,
    location: string,
    i18NItems: I18Nitem[],
    partnerBrand: string | undefined,
    partnerLogo: string | undefined,
    currency: string,
    vat: number,
    firstRegistrationDate: string | undefined,
    mileage: number,
    mileageUnitOfMeasure: string,
    previousOwnerCount: number | undefined,
    yearFirstRegistration: string | undefined,
    conditionType: string,
    subconditionType: string,
    category: string | undefined) {
    super(countrySource, campaignId, launchDate, dueDate, draft, location, i18NItems, partnerBrand, partnerLogo,
      currency, vat, firstRegistrationDate, mileage, mileageUnitOfMeasure, previousOwnerCount,
      yearFirstRegistration, conditionType, subconditionType, category);
  }
}

Me dice esto Class 'CampaignEdit' used before its declaration.ts(2449)