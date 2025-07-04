it('should uncheck all availability flags when onUseGlobal is true', () => {
  component.marketplaceId = '123';
  component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;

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
