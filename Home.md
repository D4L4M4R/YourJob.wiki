import { FormArray } from '@angular/forms';
import { FinanceModesSpecialOffers } from 'src/app/enums/enumFinanceModesSpecialOffers';
import { OfferType } from 'src/app/enums/enumOfferType';

it('should build OffersTextFields from list', () => {
  const text = new OffersTextsCreateFields();
  text.culture = 'es';
  text.label = 'label';
  text.disclaimer = 'disc';
  const result = component.buildOffersTextFieldsFromList([text]);
  expect(result.length).toBe(1);
});

it('should add a new offer and update chips', () => {
  const initialLength = component.OffersArray.length;
  component.addOffer();
  expect(component.OffersArray.length).toBe(initialLength + 1);
  expect(component.chips.offerChips.length).toBeGreaterThan(0);
});

it('should return text form group controls for an offer', () => {
  const controls = component.getTextsFormGroupControls(0);
  expect(Array.isArray(controls)).toBeTrue();
});

it('should submit and call saveUpdateCriteriaChanged', () => {
  component.allDataModel!.offersCreateViewModel!.specialOffersFields = [];
  component.onSubmit();
  expect(component.allDataModel!.createOrReplaceCampaignModel).toBeTruthy();
});

it('should convert form to allDataModel correctly', () => {
  component.CopyFormToAllDataModel();
  expect(component.allDataModel!.offersCreateViewModel!.specialOffersFields.length).toBeGreaterThan(0);
});

it('should convert to CreateOrReplaceCampaignModel', () => {
  const model = component.ConvertToCreateOrReplaceCampaignModel();
  expect(model).toBeTruthy();
  expect(model.specialOfferCode).toBeDefined();
});

it('should map offers from form', () => {
  const result = component.MapOffers();
  expect(Array.isArray(result)).toBeTrue();
});

it('should fill chips from offersCreateViewModel', () => {
  const field = new OffersCreateFields();
  field.fuelTypes = 'diesel';
  field.model = 'model1';
  field.location = 'Madrid';
  component.allDataModel!.offersCreateViewModel!.specialOffersFields = [field];

  component.fillChips();

  expect(component.chips.offerChips.length).toBe(1);
  expect(component.chips.offerChips[0].fuels).toContain('diesel');
  expect(component.chips.offerChips[0].models).toContain('model1');
  expect(component.chips.offerChips[0].locations).toContain('Madrid');
});

it('should handle onActionOnOffer correctly (add model)', () => {
  const mockEvent = {
    chipInput: { inputElement: document.createElement('input') },
    value: 'BMW'
  };
  component.onActionOnOffer({ type: 'model', action: 'add', chipEvent: mockEvent, index: 0 });
  expect(component.chips.offerChips[0].models).toContain('BMW');
});

it('should handle onActionOnOffer correctly (remove model)', () => {
  component.chips.offerChips.push({ models: ['Audi'], fuels: [], locations: [] });
  component.onActionOnOffer({ type: 'model', action: 'remove', value: 'Audi', index: 0 });
  expect(component.chips.offerChips[0].models).not.toContain('Audi');
});

it('should handle onActionOnOffer for adding text', () => {
  spyOn<any>(component, 'addText');
  component.onActionOnOffer({ type: 'text', action: 'add', index: 0 });
  expect((component as any).addText).toHaveBeenCalledWith(0);
});
