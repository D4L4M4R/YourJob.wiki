it('should reset checks when onUseGlobal is true', () => {
  // Asegúrate de inicializar completamente campaignMarketplaceDetailConfig
  component.campaignMarketplaceDetailConfig = {
    leaseAvailableChecked: true,
    loanAvailableChecked: true,
    saleAvailableChecked: true,
    leaseGlobalInfoChecked: false,
    saleGlobalInfoChecked: false,
    loanGlobalInfoChecked: false,
    SetSalePrices: jasmine.createSpy('SetSalePrices'),
    CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
    SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
    CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
    SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
    CleanLoanPrices: jasmine.createSpy('CleanLoanPrices'),
  };

  spyOn(component, 'onLeaseAvailableChange').and.callThrough();
  spyOn(component, 'onLoanAvailableChange').and.callThrough();
  spyOn(component, 'onSaleAvailableChange').and.callThrough();

  component.onUseGlobal(true);

  expect(component.campaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();

  expect(component.onLeaseAvailableChange).toHaveBeenCalledWith(false);
  expect(component.onLoanAvailableChange).toHaveBeenCalledWith(false);
  expect(component.onSaleAvailableChange).toHaveBeenCalledWith(false);
});
