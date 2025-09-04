it('addFuel should add fuel to the offer chip and clear the input', () => {
    const inputEl = document.createElement('input');
    inputEl.value = 'diesel';

    const mockEvent = {
      chipInput: { inputElement: inputEl },
      value: 'diesel'
    } as any;

    // fuerza rama "nuevo offer" (length == index)
    component.chips.offerChips = [];
    (component as any).addFuel(mockEvent, 0);

    expect(component.chips.offerChips.length).toBe(1);
    expect(component.chips.offerChips[0].fuels).toContain('diesel');
    expect(inputEl.value).toBe('');
  });

  it('onActionOnText should remove the specified text (delegates to removeText)', () => {
    // preparar un offer con 2 textos
    const offerForm = component.buildOffer(new OffersCreateFields());
    const textsFA = new FormArray([
      component.buildText({ culture: 'es', label: 'l1', disclaimer: 'd1' } as OffersTextsCreateFields),
      component.buildText({ culture: 'es', label: 'l2', disclaimer: 'd2' } as OffersTextsCreateFields),
    ]);
    offerForm.setControl('offersTextFields', textsFA);

    const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
    offersArray.setControl(0, offerForm);

    expect(textsFA.length).toBe(2);

    component.onActionOnText({ offerIndex: 0, textIndex: 0 });

    expect(textsFA.length).toBe(1);
    const remaining = (component.getTextsFormGroupControls(0) as any[])[0] as FormGroup;
    expect(remaining.get('label')?.value).toBe('l2');
  });

  it('removeText should remove a text at given indices', () => {
    const offerForm = component.buildOffer(new OffersCreateFields());
    const textsFA = new FormArray([
      component.buildText({ culture: 'es', label: 'l1', disclaimer: 'd1' } as OffersTextsCreateFields),
      component.buildText({ culture: 'es', label: 'l2', disclaimer: 'd2' } as OffersTextsCreateFields),
    ]);
    offerForm.setControl('offersTextFields', textsFA);
    const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
    offersArray.setControl(0, offerForm);

    expect(textsFA.length).toBe(2);
    (component as any).removeText(0, 1);
    expect(textsFA.length).toBe(1);
    const remaining = (component.getTextsFormGroupControls(0) as any[])[0] as FormGroup;
    expect(remaining.get('label')?.value).toBe('l1');
  });

  it('getFormGroup should return the same FormGroup instance', () => {
    const fg = new FormGroup({});
    const returned = component.getFormGroup(fg);
    expect(returned).toBe(fg);
  });

  it('textsArray should return the offersTextFields FormArray for the offer index', () => {
    const offerForm = component.buildOffer(new OffersCreateFields());
    const textsFA = new FormArray([
      component.buildText({ culture: 'es', label: 'l1', disclaimer: 'd1' } as OffersTextsCreateFields),
    ]);
    offerForm.setControl('offersTextFields', textsFA);

    const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
    offersArray.setControl(0, offerForm);

    const result = (component as any).textsArray(0);
    expect(result).toBe(textsFA);
    expect(result instanceof FormArray).toBeTrue();
  });

  it('addText should push a new text group into the offersTextFields FormArray', () => {
    const offerForm = component.buildOffer(new OffersCreateFields());
    const textsFA = new FormArray([
      component.buildText({ culture: 'es', label: 'l1', disclaimer: 'd1' } as OffersTextsCreateFields),
    ]);
    offerForm.setControl('offersTextFields', textsFA);

    const offersArray = component.manageForm.get('specialOffersFields') as FormArray;
    offersArray.setControl(0, offerForm);

    const before = textsFA.length;
    (component as any).addText(0);

    expect(textsFA.length).toBe(before + 1);
  });