import { AdvantageCodeModel, AllDataModel, OfferModel, OffersCreateFields, OffersCreateViewModel, OffersTextsCreateFields, OfferTextsModel, SpecialOffersSearchVM } from "./special-offers-wizard";

export default class SpecialOffersWizardHelper {
    static fillAllData(result: AdvantageCodeModel, allDataModel: AllDataModel): AllDataModel {
        let offersCreateViewModel = new OffersCreateViewModel();
        offersCreateViewModel.partner = SpecialOffersWizardHelper.SplitTenant(result.tenant, 0);
        offersCreateViewModel.country = SpecialOffersWizardHelper.SplitTenant(result.tenant, 1);
        offersCreateViewModel.channel = SpecialOffersWizardHelper.SplitTenant(result.tenant, 2);
        offersCreateViewModel.startDate = result.startDate;
        offersCreateViewModel.endDate = result.endDate;
        offersCreateViewModel.specialOffersFields = SpecialOffersWizardHelper.MapOffers(result.offers!);
        offersCreateViewModel.externalId = result.externalId;
        offersCreateViewModel.specialOfferCode = result.specialOfferCode;

        allDataModel!.offersCreateViewModel = offersCreateViewModel;

        let specialOffersSearchVM = new SpecialOffersSearchVM(offersCreateViewModel.specialOfferCode!, offersCreateViewModel.externalId!, offersCreateViewModel.partner, offersCreateViewModel.country, offersCreateViewModel.channel);

        allDataModel!.specialOffersSearchVM = specialOffersSearchVM;

        return allDataModel!;
    }

    static SplitTenant(tenant: string | undefined, index: number): string {
        return (tenant?.split("-"))![index];
    }

    static MapOffers(receivedOffers: OfferModel[]): OffersCreateFields[] {
        let mappedOffersList: OffersCreateFields[] = [];

        receivedOffers!.forEach(element => {
            let offer = new OffersCreateFields();
            offer.amount = element.amount?.toString();
            offer.financeMode = element.offerConditions?.financeMode;
            offer.fuelTypes = element.offerConditions?.fuelTypes?.toString();
            offer.location = element.offerConditions?.location?.toString();
            offer.make = element.offerConditions?.make;
            offer.maxPrice = element.maxPrice?.toString();
            offer.minPrice = element.minPrice?.toString();
            offer.model = element.offerConditions?.model?.toString();
            offer.offersTextFields = SpecialOffersWizardHelper.MapTexts(element.offerTexts);
            offer.type = element.type;

            mappedOffersList.push(offer);
        });

        return mappedOffersList;
    }

    static MapTexts(receivedOfferTexts: OfferTextsModel[]): OffersTextsCreateFields[] {
        let mappedTextsList: OffersTextsCreateFields[] = [];

        receivedOfferTexts.forEach(element => {
            let text = new OffersTextsCreateFields();
            text.culture = element.culture;
            text.disclaimer = element.disclaimer;
            text.label = element.label;

            mappedTextsList.push(text);
        });

        return mappedTextsList;
    }
}