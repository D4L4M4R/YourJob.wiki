  it('should save valid sale pricing and stop editing', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 10,
      downPayment: 100,
      termInMonths: 12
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

    expect(component.form?.valid).toBeTrue();
    expect((component as any).saveItem).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });