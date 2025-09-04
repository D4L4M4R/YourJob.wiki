it('onShowLeaseGlobalInfoChange should uncheck and NOT init when user cancels confirm', fakeAsync(() => {
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
  const spyInit = spyOn<any>(component, 'initLeaseData');

  component.campaignMarketplaceDetailConfig!.pricings = [{ pricingId: 'local' } as any];

  const evt = { checked: true, source: { checked: true } } as any;

  component.onShowLeaseGlobalInfoChange(evt);
  tick(); // <-- procesa el subscribe

  expect(evt.source.checked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked).toBeFalse();
  expect(spyInit).not.toHaveBeenCalled();
}));

it('onShowSaleGlobalInfoChange should uncheck and NOT init when user cancels confirm', fakeAsync(() => {
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
  const spyInit = spyOn<any>(component, 'initSaleData');

  component.campaignMarketplaceDetailConfig!.salePrices = [{ pricingId: 'localSale' } as any];

  const evt = { checked: true, source: { checked: true } } as any;

  component.onShowSaleGlobalInfoChange(evt);
  tick(); // <-- procesa el subscribe

  expect(evt.source.checked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked).toBeFalse();
  expect(spyInit).not.toHaveBeenCalled();
}));

it('onShowLoanGlobalInfoChange should uncheck and NOT init when user cancels confirm', fakeAsync(() => {
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
  const spyInit = spyOn<any>(component, 'initLoanData');

  component.campaignMarketplaceDetailConfig!.loanPrices = [{ pricingId: 'localLoan' } as any];

  const evt = { checked: true, source: { checked: true } } as any;

  component.onShowLoanGlobalInfoChange(evt);
  tick(); // <-- procesa el subscribe

  expect(evt.source.checked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked).toBeFalse();
  expect(spyInit).not.toHaveBeenCalled();
}));
