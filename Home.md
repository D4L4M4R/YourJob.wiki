Tengo este error repetido varias veces:

TypeError: Cannot read properties of undefined (reading 'offerChips')

Te paso las clases que usa el componente:

import { PaginationInfoAPIHeader } from "../core/common";
import { FinanceModesSpecialOffers } from "../enums/enumFinanceModesSpecialOffers";
import { OfferType } from "../enums/enumOfferType";

export class AllDataModel {
    specialOffersSearchVM: SpecialOffersSearchVM;
    advantageCodeModel: AdvantageCodeModel | undefined;
    offersCreateEmptyOffersVM: OffersCreateEmptyOffersVM | undefined;
    offersCreateViewModel: OffersCreateViewModel | undefined;
    createOrReplaceCampaignModel: CreateOrReplaceCampaignModel | undefined
    constructor() {
        this.specialOffersSearchVM = new SpecialOffersSearchVM("", "", "ALD", "", "carmarketB2C");
    }
}

export class AllDataModelResolved {
    allDataModel: AllDataModel | undefined;
    error?: any;
}

export class SpecialOffersSearchVM {
    code: string | undefined;
    externalId: string | undefined;
    partner: string | undefined;
    locale: string | undefined;
    channel: string | undefined;

    constructor(code: string, externalId: string, partner: string, locale: string, channel: string) {
        this.code = code,
            this.externalId = externalId,
            this.partner = partner,
            this.locale = locale,
            this.channel = channel
    }
}

export class AdvantageCodeModel {
    specialOfferCode: string | undefined;
    startDate: string | undefined;
    endDate: string | undefined;
    externalId: string | undefined;
    tenant: string | undefined;
    offers: OfferModel[] = [];
    offersCount:number|undefined;
    index:number|undefined;
}

export class PaginatedAdvantageCodeModel {
    results: AdvantageCodeModel[] = []
    paginatedInfo: PaginationInfoAPIHeader | undefined
}

export class OfferModel {
    type: string | undefined;
    amount: number | undefined;
    minPrice: number | undefined;
    maxPrice: number | undefined;
    offerConditions: OfferConditionsModel | undefined;
    offerTexts: OfferTextsModel[] = [];
}

export class OfferConditionsModel {
    financeMode: string | undefined;
    fuelTypes: string[] = [];
    location: string[] = [];
    make: string | undefined;
    model: string[] = [];
}

export class OfferTextsModel {
    culture: string | undefined;
    label: string | undefined;
    disclaimer: string | undefined;
}

export class OffersCreateViewModel {
    specialOfferCode: string | undefined;
    externalId: string | undefined;
    partner: string | undefined;
    country: string | undefined;
    channel: string | undefined;
    startDate: string | undefined;
    endDate: string | undefined;
    specialOffersFields: OffersCreateFields[] = [];
    error: string | undefined;
}

export class OffersCreateEmptyOffersVM extends OffersCreateViewModel {
    leaseOffers: number | undefined;
    cashOffers: number | undefined;
    loanOffers: number | undefined;
    leaseOfferRanges: string | undefined;
    cashOfferRanges: string | undefined;
    loanOfferRanges: string | undefined;
    globalCulture: string | undefined;
    leaseLabel: string | undefined;
    cashLabel: string | undefined;
    loanLabel: string | undefined;
    leaseDisclaimer: string | undefined;
    cashDisclaimer: string | undefined;
    loanDisclaimer: string | undefined;
}

export class OffersCreateFields {
    type: string | undefined;
    amount: string | undefined;
    financeMode: string | undefined;
    minPrice: string | undefined;
    maxPrice: string | undefined;
    fuelTypes: string | undefined;
    make: string | undefined;
    model: string | undefined;
    location: string | undefined;
    campaignId: string | undefined;
    index: string | undefined;
    offersTextFields: OffersTextsCreateFields[] = [];
}

export class OffersTextsCreateFields {
    culture: string | undefined;
    cultureError: string | undefined;
    label: string | undefined;
    labelError: string | undefined;
    disclaimer: string | undefined;
    disclaimerError: string | undefined;
    offerId: string | undefined;
    index: string | undefined;
}

export class CreateOrReplaceCampaignModel {
    specialOfferCode: string | undefined;
    startDate: string | undefined;
    endDate: string | undefined;
    offers: OfferModelApi[] = [];
    externalId: string | undefined;
    partner: string | undefined;
    country: string | undefined;
    channel: string | undefined;
}

export class OfferModelApi {
    type: OfferType | undefined;
    amount: number | undefined;
    financeMode: FinanceModesSpecialOffers | undefined;
    minPrice: number | undefined;
    maxPrice!: number | null;
    fuelTypes: string | undefined;
    make: string | undefined;
    model: string | undefined;
    location: string | undefined;
    texts: OfferTextsModel[] = [];
}

export class Chips {
    offerChips: OfferChips[] = [];
}

export class OfferChips {
    fuels: string[] = [];
    models: string[] = [];
    locations: string[] = []
}