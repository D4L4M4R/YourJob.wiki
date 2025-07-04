it('should emit onAddItem when no item is being edited', () => {
  spyOn(component.onAddItem, 'next');
  component.currentEditingItemId = '';
  component.onPricingAdding();
  expect(component.onAddItem.next).toHaveBeenCalledWith(null);
});

it('should emit onAddItem after confirmation when item is being edited', () => {
  spyOn(component.onAddItem, 'next');
  spyOn(component as any, 'openConfirmDialog').and.returnValue({ subscribe: (cb: any) => cb(true) } as any);
  component.currentEditingItemId = 'some-id';
  component.onPricingAdding();
  expect(component.onAddItem.next).toHaveBeenCalledWith(null);
});

it('should save valid sale pricing and stop editing', () => {
  const formValue = {
    pricingId: '456',
    price: 120,
    priceExcludingTaxes: 99.17,
    type: 'b2b',
    vat: 0.21
  };
  spyOn(component, 'checkDuplicateSalePricing').and.returnValue(false);
  spyOn(component, 'checkDuplicateSaleType').and.returnValue(false);
  spyOn(component, 'checkDuplicateSaleId').and.returnValue(false);
  spyOn(component as any, 'saveItem');
  spyOn(component as any, 'stopEditing');

  component.status = 0;
  component.pricingType = 2;
  component.form.setValue(formValue);
  component.savePricing();

  expect((component as any).saveItem).toHaveBeenCalledWith(formValue);
  expect((component as any).stopEditing).toHaveBeenCalled();
});

it('should not save if form is invalid', () => {
  spyOn(component, 'markAllAsTouched');
  component.form = new FormGroup({ price: new FormControl(null, Validators.required) });
  component.savePricing();
  expect(component.markAllAsTouched).toHaveBeenCalled();
});

it('should emit onCancelEdit if form is not dirty', () => {
  spyOn(component.onCancelEdit, 'next');
  spyOn(component as any, 'stopEditing');
  component.form.markAsPristine();
  component.cancel();
  expect(component.onCancelEdit.next).toHaveBeenCalled();
  expect((component as any).stopEditing).toHaveBeenCalled();
});

it('should emit onCancelEdit after confirm if form is dirty', () => {
  spyOn(component.onCancelEdit, 'next');
  spyOn(component as any, 'stopEditing');
  spyOn(component as any, 'openConfirmDialog').and.returnValue({ subscribe: (cb: any) => cb(true) } as any);
  component.form.markAsDirty();
  component.cancel();
  expect(component.onCancelEdit.next).toHaveBeenCalled();
  expect((component as any).stopEditing).toHaveBeenCalled();
});

it('should return current pricing from form', () => {
  const dummyArray = fb.array([fb.group({ pricingId: '1' })]);
  component.form = fb.group({}); // necesita tener parent
  component.form.setParent(fb.group({ lease: dummyArray }));
  const result = (component as any).currentPricings;
  expect(Array.isArray(result)).toBeTrue();
});

it('should return current loan pricing from form', () => {
  const dummyArray = fb.array([fb.group({ pricingId: '1' })]);
  component.form = fb.group({});
  component.form.setParent(fb.group({ loan: dummyArray }));
  const result = (component as any).currentLoanPricings;
  expect(Array.isArray(result)).toBeTrue();
});

it('should extract pricing details from FormArray', () => {
  const array = fb.array([
    fb.group({ pricingId: ['123'], monthFee: [100] }),
    fb.group({ pricingId: ['456'], monthFee: [200] })
  ]);
  const result = (component as any).extractPricingDetail(array);
  expect(result.length).toBe(2);
});

it('should extract loan pricing details from FormArray', () => {
  const array = fb.array([
    fb.group({ pricingId: ['aaa'], debitInterest: [3.5] }),
    fb.group({ pricingId: ['bbb'], debitInterest: [2.0] })
  ]);
  const result = (component as any).extractLoanPricingDetail(array);
  expect(result.length).toBe(2);
});

it('should detect duplicate lease or loan pricing', () => {
  component.pricingType = 0;
  component['currentIndex'] = -1;
  component.form = fb.group({
    downPayment: [1000],
    yearKms: [15000],
    termInMonths: [36]
  });
  const leaseArray = fb.array([
    fb.group({ downPayment: [1000], yearKms: [15000], termInMonths: [36] })
  ]);
  const loanArray = fb.array([]);
  component.form.setParent(fb.group({ lease: leaseArray, loan: loanArray }));
  const result = component.checkDuplicateLeaseLoanPricing();
  expect(result).toBe(true);
});

it('should detect duplicate sale pricing', () => {
  const array = fb.array([
    fb.group({ price: [120] }),
    fb.group({ price: [130] })
  ]);
  component.form = fb.group({ price: [120] });
  component['currentIndex'] = 1;
  component.form.setParent(fb.group({ sale: array }));
  const result = component.checkDuplicateSalePricing();
  expect(result).toBe(true);
});

it('should detect duplicate sale type', () => {
  const array = fb.array([
    fb.group({ type: ['b2b'] }),
    fb.group({ type: ['b2c'] })
  ]);
  component.form = fb.group({ type: ['b2b'] });
  component['currentIndex'] = 1;
  component.form.setParent(fb.group({ sale: array }));
  const result = component.checkDuplicateSaleType();
  expect(result).toBe(true);
});

it('should detect duplicate lease/loan ID', () => {
  const pricingId = 'DUPLICATE-ID';
  component.pricingType = 0;
  component['currentIndex'] = 1;
  component.form = fb.group({ pricingId: [pricingId] });

  const leaseArray = fb.array([
    fb.group({ pricingId: [pricingId] })
  ]);
  const loanArray = fb.array([]);
  const parent = fb.group({ lease: leaseArray, loan: loanArray, sale: fb.group({ pricingId: [pricingId] }) });
  component.form.setParent(parent);

  const result = component.checkDuplicateLeaseLoanId();
  expect(result).toBe(true);
});
