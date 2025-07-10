it('should return text form group controls for an offer', () => {
  const offerFormGroup = component.buildOffer(new OffersCreateFields());
  const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
  offersArray.setControl(0, offerFormGroup);

  const offersTextFields = new FormArray([
    component.buildText(new OffersTextsCreateFields())
  ]);
  offerFormGroup.setControl('offersTextFields', offersTextFields);

  const controls = component.getTextsFormGroupControls(0);
  expect(Array.isArray(controls)).toBeTrue();
});
