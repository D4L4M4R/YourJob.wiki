  it('should push a new marketplace when list has items but no matching id (persistCampaignResolvedPricings)', () => {
    component.marketplaceId = 'target';
    component.campaignDetailResolved = {
      campaignDetail: {
        campaignMarketplaces: [{ marketplaceId: 'other' } as any], // length > 0, pero sin match
      }
    } as any;

    const lease = [{ pricingId: 'p1' }] as any;
    const loan  = [{ pricingId: 'l1' }] as any;
    const sale  = [{ pricingId: 's1' }] as any;
    const modes = ['Lease', 'Loan'];

    (component as any).persistCampaignResolvedPricings(lease, sale, loan, modes);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces!;
    expect(cms.length).toBe(2);
    const newEntry = cms[1];
    expect(newEntry.pricings).toEqual(lease);
    expect(newEntry.salePrices).toEqual(sale);
    expect(newEntry.loanPrices).toEqual(loan);
    // En esta rama no se establece marketplaceId explícitamente; no lo comprobamos.
  });

  // -------- onShowLeaseGlobalInfoChange: ELSE branches --------

  it('onShowLeaseGlobalInfoChange should init with GLOBAL when checked=true and there are NO local lease prices', () => {
    const spyInit = spyOn<any>(component, 'initLeaseData');
    component.campaignLeasePricings = [{ pricingId: 'globalLease' } as any];
    component.campaignMarketplaceDetailConfig!.pricings = undefined; // dispara el else interno
    component.onShowLeaseGlobalInfoChange({ checked: true, source: {} });

    expect(spyInit).toHaveBeenCalledWith(component.campaignLeasePricings, true);
  });

  it('onShowLeaseGlobalInfoChange should clear when checked=false', () => {
    const spyInit = spyOn<any>(component, 'initLeaseData');
    component.onShowLeaseGlobalInfoChange({ checked: false, source: {} });

    expect(spyInit).toHaveBeenCalledWith(undefined, true);
  });

  it('onShowLeaseGlobalInfoChange should uncheck and NOT init when user cancels confirm', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
    const spyInit = spyOn<any>(component, 'initLeaseData');

    component.campaignMarketplaceDetailConfig!.pricings = [{ pricingId: 'local' } as any];

    const evt = { checked: true, source: { checked: true } };
    component.onShowLeaseGlobalInfoChange(evt as any);

    expect(evt.source.checked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked).toBeFalse();
    expect(spyInit).not.toHaveBeenCalled();
  });

  // -------- onShowSaleGlobalInfoChange: ELSE branches --------

  it('onShowSaleGlobalInfoChange should init with GLOBAL when checked=true and there are NO local sale prices', () => {
    const spyInit = spyOn<any>(component, 'initSaleData');
    component.campaignSalePrices = [{ pricingId: 'globalSale' } as any];
    component.campaignMarketplaceDetailConfig!.salePrices = undefined;

    component.onShowSaleGlobalInfoChange({ checked: true, source: {} });

    expect(spyInit).toHaveBeenCalledWith(component.campaignSalePrices, true);
  });

  it('onShowSaleGlobalInfoChange should clear when checked=false', () => {
    const spyInit = spyOn<any>(component, 'initSaleData');
    component.onShowSaleGlobalInfoChange({ checked: false, source: {} });

    expect(spyInit).toHaveBeenCalledWith(undefined, true);
  });

  it('onShowSaleGlobalInfoChange should uncheck and NOT init when user cancels confirm', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
    const spyInit = spyOn<any>(component, 'initSaleData');

    component.campaignMarketplaceDetailConfig!.salePrices = [{ pricingId: 'localSale' } as any];

    const evt = { checked: true, source: { checked: true } };
    component.onShowSaleGlobalInfoChange(evt as any);

    expect(evt.source.checked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked).toBeFalse();
    expect(spyInit).not.toHaveBeenCalled();
  });

  // -------- onShowLoanGlobalInfoChange: ELSE branches --------

  it('onShowLoanGlobalInfoChange should init with GLOBAL when checked=true and there are NO local loan prices', () => {
    const spyInit = spyOn<any>(component, 'initLoanData');
    component.campaignLoanPrices = [{ pricingId: 'globalLoan' } as any];
    component.campaignMarketplaceDetailConfig!.loanPrices = undefined;

    component.onShowLoanGlobalInfoChange({ checked: true, source: {} });

    expect(spyInit).toHaveBeenCalledWith(component.campaignLoanPrices, true);
  });

  it('onShowLoanGlobalInfoChange should clear when checked=false', () => {
    const spyInit = spyOn<any>(component, 'initLoanData');
    component.onShowLoanGlobalInfoChange({ checked: false, source: {} });

    expect(spyInit).toHaveBeenCalledWith(undefined, true);
  });

  it('onShowLoanGlobalInfoChange should uncheck and NOT init when user cancels confirm', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
    const spyInit = spyOn<any>(component, 'initLoanData');

    component.campaignMarketplaceDetailConfig!.loanPrices = [{ pricingId: 'localLoan' } as any];

    const evt = { checked: true, source: { checked: true } };
    component.onShowLoanGlobalInfoChange(evt as any);

    expect(evt.source.checked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked).toBeFalse();
    expect(spyInit).not.toHaveBeenCalled();
  });
