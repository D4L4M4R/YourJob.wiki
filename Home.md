import { FormArray } from '@angular/forms';
import { ManageSpecialOffersWizardComponent } from './manage-special-offers-wizard.component';
import { OffersCreateFields, OffersTextsCreateFields } from '../special-offers-wizard';

// Test for MapOffers method
it('should correctly map offers from form values to OfferModelApi objects', () => {
  component.chips.offerChips = [{
    fuels: ['gasolina'],
    locations: ['Madrid'],
    models: ['Focus']
  }];

  const offerFormGroup = component.buildOffer({
    amount: '1000',
    financeMode: 'Cash',
    type: 'Cash',
    minPrice: '100',
    maxPrice: '1500',
    fuelTypes: '',
    make: 'Ford',
    model: '',
    location: '',
    offersTextFields: [
      { culture: 'es', label: 'Label', disclaimer: 'Disclaimer' } as OffersTextsCreateFields
    ],
  } as OffersCreateFields);

  const formArray = new FormArray([]);
  formArray.push(offerFormGroup);
  component.manageForm.setControl('specialOffersFields', formArray);

  const result = component.MapOffers();

  expect(result.length).toBe(1);
  expect(result[0].amount).toBe(1000);
  expect(result[0].fuelTypes).toBe('gasolina');
  expect(result[0].location).toBe('Madrid');
  expect(result[0].model).toBe('Focus');
  expect(result[0].type).toBeDefined();
});

// Test for onActionOnOffer method - remove fuel
it('should remove fuel on action type "fuel" with action "remove"', () => {
  component.chips.offerChips = [{ fuels: ['diesel'], locations: [], models: [] }];
  component.onActionOnOffer({ type: 'fuel', action: 'remove', value: 'diesel', index: 0 });
  expect(component.chips.offerChips[0].fuels).not.toContain('diesel');
});

// Test for onActionOnOffer method - remove location
it('should remove location on action type "location" with action "remove"', () => {
  component.chips.offerChips = [{ fuels: [], locations: ['Sevilla'], models: [] }];
  component.onActionOnOffer({ type: 'location', action: 'remove', value: 'Sevilla', index: 0 });
  expect(component.chips.offerChips[0].locations).not.toContain('Sevilla');
});

// Test for onActionOnOffer method - remove offer
it('should remove offer from chips and form on action type "offer" with action "remove"', () => {
  const offer = component.buildOffer(new OffersCreateFields());
  const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
  offersArray.push(offer);
  component.chips.offerChips.push({ fuels: [], locations: [], models: [] });

  const initialLength = component.OffersArray.length;
  component.onActionOnOffer({ type: 'offer', action: 'remove', index: 0 });

  expect(component.OffersArray.length).toBe(initialLength - 1);
  expect(component.chips.offerChips.length).toBe(0);
});
