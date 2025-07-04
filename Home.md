it('should return false on submit if no prices are included', () => {
  component.includeLeasePrices = false;
  component.includeLoanPrices = false;
  component.includeSalePrices = false;
  component.mainForm = component['fb'].group({});

  const result = component['onSubmit']();

  expect(result).toBeFalse();
});

it('should return true in checkAtLeastOne if lease has values', () => {
  component.includeLeasePrices = true;
  component.leaseForm.push(component['fb'].group({}));
  
  const result = component.checkAtLeastOne();
  
  expect(result).toBeTrue();
});

it('should reset saleForm and set includeSalePrices to false if unchecked and confirmed', () => {
  const mockEvent = { checked: false, source: { checked: true } };
  spyOn(component as any, 'openGenericConfirmDialog').and.returnValue(of(true));
  component.saleForm.push(component['fb'].group({}));
  component.includeSalePrices = true;

  component.onToggleChangeIncludeSalePrices(mockEvent);

  expect(component.includeSalePrices).toBeFalse();
  expect(component.saleForm.length).toBe(0);
});

it('should not uncheck lease if dialog response is false', () => {
  const mockEvent = { checked: false, source: { checked: true } };
  spyOn(component as any, 'openGenericConfirmDialog').and.returnValue(of(false));

  component.includeLeasePrices = true;
  component.leaseForm.push(component['fb'].group({}));

  component.onToggleChangeIncludeLeasePrices(mockEvent);

  expect(mockEvent.source.checked).toBeTrue();
  expect(component.includeLeasePrices).toBeTrue();
});

it('should return true from canDeactivate when no prices included', (done) => {
  component.includeLeasePrices = false;
  component.includeLoanPrices = false;
  component.includeSalePrices = false;
  component.disabled = false;

  spyOn(component as any, 'canDeactivateBase').and.returnValue(of(true));

  component.canDeactivate().subscribe((res) => {
    expect(res).toBeTrue();
    done();
  });
});
