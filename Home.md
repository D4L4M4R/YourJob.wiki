it('should return early if duplicate lease/loan pricing is detected', () => {
  const formValue = {
    pricingId: '123',
    vat: 0.21,
    monthFee: 100,
    downPayment: 0,
    termInMonths: 12
  };
  component.status = FormStatus.New;
  component.pricingType = PricingType.lease;

  spyOn(component, 'checkDuplicateLeaseLoanPricing').and.returnValue(true);
  spyOn(component, 'checkDuplicateLeaseLoanId').and.returnValue(false);
  const saveSpy = spyOn(component as any, 'saveItem');
  const stopSpy = spyOn(component as any, 'stopEditing');

  component.form.setValue(formValue);
  component.savePricing();

  expect(saveSpy).not.toHaveBeenCalled();
  expect(stopSpy).not.toHaveBeenCalled();
});



it('should calculate monthFeeExcludingTaxes and save item for lease pricing', () => {
  const formValue = {
    pricingId: '123',
    vat: 0.21,
    monthFee: 121,
    downPayment: 0,
    termInMonths: 12
  };

  const expectedMonthFeeExcludingTaxes = 100;

  component.status = FormStatus.New;
  component.pricingType = PricingType.lease;

  spyOn(component, 'checkDuplicateLeaseLoanPricing').and.returnValue(false);
  spyOn(component, 'checkDuplicateLeaseLoanId').and.returnValue(false);
  const saveSpy = spyOn(component as any, 'saveItem');
  const stopSpy = spyOn(component as any, 'stopEditing');

  component.form = fb.group({
    pricingId: [formValue.pricingId],
    vat: [formValue.vat],
    monthFee: [formValue.monthFee],
    downPayment: [formValue.downPayment],
    termInMonths: [formValue.termInMonths]
  });

  component.savePricing();

  expect(saveSpy).toHaveBeenCalled();
  const savedData = saveSpy.calls.mostRecent().args[0];
  expect(savedData.monthFeeExcludingTaxes).toBeCloseTo(expectedMonthFeeExcludingTaxes, 1);
  expect(stopSpy).toHaveBeenCalled();
});
