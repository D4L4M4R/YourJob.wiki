it('should apply global sale info if confirmed in onShowSaleGlobalInfoChange', () => {
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
  component.campaignSalePrices = [{ pricingId: 'globalSale' } as any];

  fakeCampaignMarketplaceDetailConfig.salePrices = [{ pricingId: 'old' }];
  component.onShowSaleGlobalInfoChange({ checked: true, source: {} });

  expect(fakeCampaignMarketplaceDetailConfig.SetSalePrices).toHaveBeenCalled();
  expect(component.mainForm.dirty).toBeTrue();
});
