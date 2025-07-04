it('should apply global loan info if confirmed in onShowLoanGlobalInfoChange', () => {
  spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
  component.campaignLoanPrices = [{ pricingId: 'globalLoan' } as any];

  fakeCampaignMarketplaceDetailConfig.loanPrices = [{ pricingId: 'old' }];
  component.onShowLoanGlobalInfoChange({ checked: true, source: {} });

  expect(fakeCampaignMarketplaceDetailConfig.SetLoanPrices).toHaveBeenCalled();
  expect(component.mainForm.dirty).toBeTrue();
});
