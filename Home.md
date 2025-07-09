it('should return controls of offersTextFields from offersArray', () => {
  const offersTextFields = new FormArray([
    new FormGroup({}),
    new FormGroup({})
  ]);
  const offerGroup = new FormGroup({
    offersTextFields: offersTextFields
  });

  component.offersArray = new FormArray([offerGroup]);
  const controls = component.getTextsFormGroupControls(0);
  expect(controls?.length).toBe(2);
});


it('should return FormGroup from offersTextFields at given textIndex', () => {
  const textGroup = new FormGroup({});
  const offersTextFields = new FormArray([textGroup]);
  const offerGroup = new FormGroup({
    offersTextFields: offersTextFields
  });

  component.offersArray = new FormArray([offerGroup]);
  component.i = 0;
  const result = component.getFormGroup(0);
  expect(result).toBe(textGroup);
});

it('should emit onActionInText event when removeText is called', () => {
  spyOn(component.onActionInText, 'emit');
  component.removeText(1, 2);
  expect(component.onActionInText.emit).toHaveBeenCalledWith({ offerIndex: 1, textIndex: 2 });
});

it('should return null if offersArray is undefined', () => {
  component.offersArray = undefined;
  const result = component.getTextsFormGroupControls(0);
  expect(result).toBeNull();
});

it('should return null if offersArray is undefined', () => {
  component.offersArray = undefined;
  const result = component.getFormGroup(0);
  expect(result).toBeNull();
});
