special-offers-wizard.helper.spec.ts

import SpecialOffersWizardHelper from './special-offers-wizard.helper';
import {
  AdvantageCodeModel,
  AllDataModel,
  OfferModel,
  OfferConditionsModel,
  OfferTextsModel,
  OffersTextsCreateFields
} from './special-offers-wizard';

describe('SpecialOffersWizardHelper', () => {

  it('should correctly split tenant string', () => {
    const tenant = 'ALD-ES-carmarketB2C';
    expect(SpecialOffersWizardHelper.SplitTenant(tenant, 0)).toBe('ALD');
    expect(SpecialOffersWizardHelper.SplitTenant(tenant, 1)).toBe('ES');
    expect(SpecialOffersWizardHelper.SplitTenant(tenant, 2)).toBe('carmarketB2C');
  });

  it('should map texts correctly', () => {
    const texts: OfferTextsModel[] = [
      { culture: 'es-ES', label: 'Label1', disclaimer: 'Disclaimer1' },
      { culture: 'en-GB', label: 'Label2', disclaimer: 'Disclaimer2' }
    ];

    const result = SpecialOffersWizardHelper.MapTexts(texts);

    expect(result.length).toBe(2);
    expect(result[0]).toEqual(jasmine.objectContaining({
      culture: 'es-ES',
      label: 'Label1',
      disclaimer: 'Disclaimer1'
    }));
  });

  it('should map offers correctly', () => {
    const offer: OfferModel = {
      amount: 1000,
      maxPrice: 20000,
      minPrice: 10000,
      type: 'discount',
      offerConditions: {
        financeMode: 'Lease',
        fuelTypes: ['Diesel'],
        location: ['Madrid'],
        make: 'Audi',
        model: ['A3']
      },
      offerTexts: [{
        culture: 'es-ES',
        label: 'Oferta',
        disclaimer: 'Condiciones'
      }]
    };

    const result = SpecialOffersWizardHelper.MapOffers([offer]);

    expect(result.length).toBe(1);
    const mapped = result[0];

    expect(mapped.amount).toBe('1000');
    expect(mapped.financeMode).toBe('Lease');
    expect(mapped.fuelTypes).toBe('Diesel');
    expect(mapped.location).toBe('Madrid');
    expect(mapped.make).toBe('Audi');
    expect(mapped.model).toBe('A3');
    expect(mapped.offersTextFields.length).toBe(1);
  });

  it('should fill allDataModel correctly', () => {
    const result = new AdvantageCodeModel();
    result.tenant = 'ALD-ES-carmarketB2C';
    result.startDate = '2025-01-01';
    result.endDate = '2025-12-31';
    result.externalId = 'ext123';
    result.specialOfferCode = 'offer123';
    result.offers = [{
      amount: 500,
      maxPrice: 30000,
      minPrice: 15000,
      type: 'discount',
      offerConditions: {
        financeMode: 'Loan',
        fuelTypes: ['Gasoline'],
        location: ['Barcelona'],
        make: 'Seat',
        model: ['Ibiza']
      },
      offerTexts: [{
        culture: 'es-ES',
        label: 'Oferta especial',
        disclaimer: 'Condiciones especiales'
      }]
    }];

    const allData = new AllDataModel();
    const resultModel = SpecialOffersWizardHelper.fillAllData(result, allData);

    expect(resultModel.offersCreateViewModel?.partner).toBe('ALD');
    expect(resultModel.offersCreateViewModel?.country).toBe('ES');
    expect(resultModel.offersCreateViewModel?.channel).toBe('carmarketB2C');
    expect(resultModel.offersCreateViewModel?.specialOffersFields.length).toBe(1);
    expect(resultModel.specialOffersSearchVM.code).toBe('offer123');
    expect(resultModel.specialOffersSearchVM.externalId).toBe('ext123');
  });

});
