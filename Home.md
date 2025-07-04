it('should submit when all valid and at least one price is included', () => {
  component.includeLeasePrices = true;
  component.includeLoanPrices = true;
  component.includeSalePrices = true;

  component.saleForm.push(component['fb'].group({}));
  component.leaseForm.push(component['fb'].group({}));
  component.loanForm.push(component['fb'].group({}));

  spyOn(component, 'checkAtLeastOne').and.returnValue(true);
  component.campaignDetailResolved = {
    campaignModificationEntity: {},
  } as any;

  const result = component['onSubmit']();
  expect(result).toBeTrue();
});


it('should initialize sale data if salePrices exist', () => {
  const fakePricing = { pricingId: 1, price: 100, type: 'cash' } as any;
  component.campaignDetailResolved = {
    campaignModificationEntity: {
      salePrices: [fakePricing]
    }
  } as any;

  component.mainForm = component['fb'].group({
    sale: component['fb'].array([])
  });

  component['initSaleData']();

  expect(component.includeSalePrices).toBeTrue();
  expect(component.saleForm.length).toBe(1);
});


it('should initialize lease data if leasingPrices exist', () => {
  const fakeLease = { pricingId: 1, termInMonths: 12, monthFee: 200 } as any;
  component.campaignDetailResolved = {
    campaignModificationEntity: {
      leasingPrices: [fakeLease]
    }
  } as any;

  component.mainForm = component['fb'].group({
    lease: component['fb'].array([])
  });

  component['initLeaseData']();

  expect(component.includeLeasePrices).toBeTrue();
  expect(component.leaseForm.length).toBe(1);
});


it('should initialize loan data if loanPrices exist', () => {
  const fakeLoan = { pricingId: 1, termInMonths: 24, monthFee: 150 } as any;
  component.campaignDetailResolved = {
    campaignModificationEntity: {
      loanPrices: [fakeLoan]
    }
  } as any;

  component.mainForm = component['fb'].group({
    loan: component['fb'].array([])
  });

  component['initLoanData']();

  expect(component.includeLoanPrices).toBeTrue();
  expect(component.loanForm.length).toBe(1);
});


it('should reset leaseForm and set includeLeasePrices to false if dialog confirms', () => {
  const mockEvent = { checked: false, source: { checked: true } };
  spyOn(component as any, 'openGenericConfirmDialog').and.returnValue(of(true));
  component.mainForm = component['fb'].group({
    lease: component['fb'].array([component['fb'].group({})])
  });

  component.onToggleChangeIncludeLeasePrices(mockEvent);

  expect(component.includeLeasePrices).toBeFalse();
  expect(component.leaseForm.length).toBe(0);
});

it('should reset loanForm and set includeLoanPrices to false if dialog confirms', () => {
  const mockEvent = { checked: false, source: { checked: true } };
  spyOn(component as any, 'openGenericConfirmDialog').and.returnValue(of(true));
  component.mainForm = component['fb'].group({
    loan: component['fb'].array([component['fb'].group({})])
  });

  component.onToggleChangeIncludeLoanPrices(mockEvent);

  expect(component.includeLoanPrices).toBeFalse();
  expect(component.loanForm.length).toBe(0);
});
