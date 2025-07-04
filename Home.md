// Test para ngOnInit
it('should initialize form on ngOnInit', () => {
  component.ngOnInit();
  expect(component.mainForm).toBeDefined();
  expect(component.mainForm.get('lease')).toBeTruthy();
  expect(component.mainForm.get('loan')).toBeTruthy();
  expect(component.mainForm.get('sale')).toBeTruthy();
});

// Test para onLeaseAvailableChange
it('should clear leaseForm when leaseAvailable is unchecked', () => {
  spyOn(component.leaseForm, 'clear').and.callThrough();

  component.onLeaseAvailableChange({ checked: false });

  expect(component.leaseForm.clear).toHaveBeenCalled();
  expect(fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
});

// Test para onLoanAvailableChange
it('should clear loanForm when loanAvailable is unchecked', () => {
  spyOn(component.loanForm, 'clear').and.callThrough();

  component.onLoanAvailableChange({ checked: false });

  expect(component.loanForm.clear).toHaveBeenCalled();
  expect(fakeCampaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
});

// Test para onSaleAvailableChange
it('should clear saleForm when saleAvailable is unchecked', () => {
  spyOn(component.saleForm, 'clear').and.callThrough();

  component.onSaleAvailableChange({ checked: false });

  expect(component.saleForm.clear).toHaveBeenCalled();
  expect(fakeCampaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();
});

// Test para onUseGlobal(true)
it('should reset checks when onUseGlobal is true', () => {
  spyOn(component, 'onLeaseAvailableChange').and.callThrough();
  spyOn(component, 'onLoanAvailableChange').and.callThrough();
  spyOn(component, 'onSaleAvailableChange').and.callThrough();

  component.onUseGlobal(true);

  expect(fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
  expect(fakeCampaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
  expect(fakeCampaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();

  expect(component.onLeaseAvailableChange).toHaveBeenCalled();
  expect(component.onLoanAvailableChange).toHaveBeenCalled();
  expect(component.onSaleAvailableChange).toHaveBeenCalled();
});

// Test para onSubmit con samePricesAsGlobals = true
it('should call deletePricings on submit if samePricesAsGlobals is true', () => {
  component.marketplaceId = '123';
  component.samePricesAsGlobals = true;
  mockCampaignModificationService.deletePricings.and.returnValue(of({}));

  component.onSubmit();

  expect(mockCampaignModificationService.deletePricings).toHaveBeenCalled();
});

// Test para canDeactivate con formulario sucio
it('should open confirm dialog on canDeactivate if form is dirty', fakeAsync(() => {
  component.mainForm.markAsDirty();
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));

  let result = false;
  component.canDeactivate().subscribe(r => result = r);
  tick();

  expect(component['openGenericConfirmDialog']).toHaveBeenCalled();
  expect(result).toBeTrue();
}));

// Test para openModal
it('should open modal with correct parameters on openModal', () => {
  spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));
  const fakeEvent = { target: { getBoundingClientRect: () => ({ left: 100 }) } } as MouseEvent;

  component.openModal(fakeEvent, PricingType.sale);

  expect(component['popupService'].openPopup).toHaveBeenCalledWith(
    'Global sale pricings',
    PricingType.sale,
    component.campaignSalePrices,
    150,
    100
  );
});
