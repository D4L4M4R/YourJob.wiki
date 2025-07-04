it('should compare loan items correctly', () => {
  const loanItem = { downPayment: 1000, termInMonths: 24 } as any;
  const result = component.compareLoanItem(loanItem, 1000, undefined, 24);
  expect(result).toBe(true);
});

it('should return month fee excluding taxes correctly', () => {
  const result = component['getMonthFeeExcludingTaxes'](121, 0.21);
  expect(result).toBeCloseTo(100, 1);
});

it('should return total amount to be paid', () => {
  const result = component['getTotalAmountToBePaid'](100, 12, 200);
  expect(result).toBe(1000);
});

it('should return 0 if result of total amount to be paid is negative', () => {
  const result = component['getTotalAmountToBePaid'](100, 2, 300);
  expect(result).toBe(0);
});

it('should update down payment validation', () => {
  component.form.get('monthFee')?.setValue(100);
  component.form.get('termInMonths')?.setValue(12);
  component['updateDownPaymentValidation']();
  const validators = component.form.get('downPayment')?.validator?.({} as any);
  expect(validators?.['max']).toBeUndefined(); // validators ejecutados sin errores
  expect(component.validateMaxDownPaymentMessage).toBe('1200');
});

it('should mark all controls as touched', () => {
  const control = component.form.get('monthFee')!;
  spyOn(control, 'markAsTouched');
  component.markAllAsTouched();
  expect(control.markAsTouched).toHaveBeenCalledWith({ onlySelf: true });
});

it('should detect value in master data', () => {
  const result = component['valueIsInMasterData']('km', [{ value: 'km', code: '1' }]);
  expect(result).toBe(true);
});

it('should return false if value not in master data', () => {
  const result = component['valueIsInMasterData']('miles', [{ value: 'km', code: '1' }]);
  expect(result).toBe(false);
});

it('should reset the form when stopEditing is called', () => {
  const spy = spyOn(component.form, 'reset');
  component['stopEditing']();
  expect(spy).toHaveBeenCalled();
});

it('should call onSaveItem with pricingData if status is New', () => {
  component.status = 0; // FormStatus.New
  const pricingData = { price: 100 } as any;
  spyOn(component.onSaveItem, 'next');
  component['saveItem'](pricingData);
  expect(component.onSaveItem.next).toHaveBeenCalledWith(pricingData);
});

it('should call onSaveItem with pricingData if status is Edit', () => {
  component.status = 1; // FormStatus.Edit
  const pricingData = { price: 200 } as any;
  spyOn(component.onSaveItem, 'next');
  component['saveItem'](pricingData);
  expect(component.onSaveItem.next).toHaveBeenCalledWith(pricingData);
});

it('should detect duplicated sale ID', () => {
  const formArray = fb.array([
    fb.group({ pricingId: ['123'] }),
    fb.group({ pricingId: ['456'] }),
  ]);
  component.form = fb.group({ pricingId: ['123'] });
  component['currentIndex'] = 1;
  component.form.setParent(fb.group({ sale: formArray }));
  const result = component.checkDuplicateSaleId();
  expect(result).toBe(true);
});

it('should not detect duplicated sale ID when no match', () => {
  const formArray = fb.array([
    fb.group({ pricingId: ['123'] }),
    fb.group({ pricingId: ['456'] }),
  ]);
  component.form = fb.group({ pricingId: ['789'] });
  component['currentIndex'] = 1;
  component.form.setParent(fb.group({ sale: formArray }));
  const result = component.checkDuplicateSaleId();
  expect(result).toBe(false);
});
