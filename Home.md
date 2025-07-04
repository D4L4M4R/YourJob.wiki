it('should uncheck all availability flags when onUseGlobal is true', () => {
  // Simula el estado inicial
  fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked = true;
  fakeCampaignMarketplaceDetailConfig.loanAvailableChecked = true;
  fakeCampaignMarketplaceDetailConfig.saleAvailableChecked = true;

  // Asignación explícita
  component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;

  // Espías a los setters que internamente deberían llamarse con "false"
  spyOn(component, 'onLeaseAvailableChange').and.callFake((value) => {
    component.campaignMarketplaceDetailConfig!.leaseAvailableChecked = value;
  });
  spyOn(component, 'onLoanAvailableChange').and.callFake((value) => {
    component.campaignMarketplaceDetailConfig!.loanAvailableChecked = value;
  });
  spyOn(component, 'onSaleAvailableChange').and.callFake((value) => {
    component.campaignMarketplaceDetailConfig!.saleAvailableChecked = value;
  });

  component.onUseGlobal(true);

  expect(component.campaignMarketplaceDetailConfig!.leaseAvailableChecked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig!.loanAvailableChecked).toBeFalse();
  expect(component.campaignMarketplaceDetailConfig!.saleAvailableChecked).toBeFalse();

  expect(component.onLeaseAvailableChange).toHaveBeenCalledWith(false);
  expect(component.onLoanAvailableChange).toHaveBeenCalledWith(false);
  expect(component.onSaleAvailableChange).toHaveBeenCalledWith(false);
});
