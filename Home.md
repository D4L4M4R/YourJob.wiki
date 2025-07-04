it('should apply global lease info if confirmed in onShowLeaseGlobalInfoChange', () => {
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
  component.campaignLeasePricings = [{ pricingId: 'globalLease' } as any];

  fakeCampaignMarketplaceDetailConfig.pricings = [{ pricingId: 'old' }];
  component.onShowLeaseGlobalInfoChange({ checked: true, source: {} });

  expect(fakeCampaignMarketplaceDetailConfig.SetLeasePrices).toHaveBeenCalled();
  expect(component.mainForm.dirty).toBeTrue();
});
