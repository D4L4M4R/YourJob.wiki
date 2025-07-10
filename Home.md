it('should convert form to allDataModel correctly', () => {
  const offerFormGroup = component.buildOffer(new OffersCreateFields());
  const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
  offersArray.setControl(0, offerFormGroup);

  // Añadir textos válidos
  offerFormGroup.setControl('offersTextFields', new FormArray([
    component.buildText({ culture: 'es', label: 'label', disclaimer: 'text' } as OffersTextsCreateFields)
  ]));

  // Simular datos en los chips
  component.chips.offerChips = [{
    fuels: ['gasolina'],
    locations: ['Madrid'],
    models: ['Focus']
  }];

  component.CopyFormToAllDataModel();

  expect(component.allDataModel!.offersCreateViewModel!.specialOffersFields.length).toBeGreaterThan(0);
});
