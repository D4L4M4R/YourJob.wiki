it('should return true in compareLoanItem when values match', () => {
  const price = { downPayment: 1000, termInMonths: 36 } as any;
  const result = component.compareLoanItem(price, 1000, 15000, 36);
  expect(result).toBe(true);
});

it('should return false in compareLoanItem when termInMonths mismatches', () => {
  const price = { downPayment: 1000, termInMonths: 30 } as any;
  const result = component.compareLoanItem(price, 1000, 15000, 36);
  expect(result).toBe(false);
});

it('should return calculated monthFeeExcludingTaxes rounded', () => {
  const result = component['getMonthFeeExcludingTaxes'](121, 0.21); // 121 / 1.21 = 100
  expect(result).toBe(100);
});

it('should return 0 when monthFee is falsy', () => {
  const result = component['getMonthFeeExcludingTaxes'](0, 0.21);
  expect(result).toBe(0);
});

it('should calculate totalAmountToBePaid correctly', () => {
  const result = component['getTotalAmountToBePaid'](200, 10, 100);
  expect(result).toBe(1900); // 200*10 - 100
});

it('should return 0 when result is negative', () => {
  const result = component['getTotalAmountToBePaid'](100, 5, 1000); // 500 - 1000 = -500
  expect(result).toBe(0);
});

it('should apply min and max validators to downPayment', () => {
  component.form = fb.group({
    monthFee: [200],
    termInMonths: [10],
    downPayment: [500]
  });

  component['updateDownPaymentValidation']();

  const control = component.form.get('downPayment');
  expect(control?.validator).toBeTruthy();

  control?.setValue(2500); // mayor que 2000 = 200*10
  const errors = control?.errors;
  expect(errors?.['max']).toBeTruthy();
});

it('should mark all form controls as touched', () => {
  const control1 = new FormControl();
  const control2 = new FormControl();
  spyOn(control1, 'markAsTouched');
  spyOn(control2, 'markAsTouched');

  component.form = new FormGroup({
    control1,
    control2
  });

  component.markAllAsTouched();

  expect(control1.markAsTouched).toHaveBeenCalledWith({ onlySelf: true });
  expect(control2.markAsTouched).toHaveBeenCalledWith({ onlySelf: true });
});

it('should return true if value is in masterData', () => {
  const result = (component as any)['valueIsInMasterData']('km', [{ code: '1', value: 'km' }]);
  expect(result).toBe(true);
});

it('should return false if value is not in masterData', () => {
  const result = (component as any)['valueIsInMasterData']('miles', [{ code: '1', value: 'km' }]);
  expect(result).toBe(false);
});
