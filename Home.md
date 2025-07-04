describe('onSubmit', () => {
  it('should do nothing if marketplaceId is undefined', () => {
    component.marketplaceId = undefined;

    const spy = spyOn<any>(component, 'checkValidData');
    component['onSubmit']();

    expect(spy).not.toHaveBeenCalled();
  });

  it('should return if checkValidData() returns false', () => {
    component.marketplaceId = 'mp1';
    spyOn<any>(component, 'checkValidData').and.returnValue(false);

    component['onSubmit']();

    expect(mockPricingModificationService.updatePricings).not.toHaveBeenCalled();
    expect(mockPricingModificationService.deletePricings).not.toHaveBeenCalled();
  });

  it('should call deletePricings if samePricesAsGlobals is true', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = true;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    spyOn<any>(component, 'persistCampaignResolvedPricings');
    spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    mockPricingModificationService.deletePricings.and.returnValue(of({}));

    component['onSubmit']();

    expect(mockPricingModificationService.deletePricings).toHaveBeenCalled();
    expect(component['persistCampaignResolvedPricings']).toHaveBeenCalledWith(undefined, undefined, undefined, undefined);
    expect(component['handleApiResponse']).toHaveBeenCalled();
  });

  it('should call updatePricings and persist data if samePricesAsGlobals is false', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    const mockData = {
      pricings: [{ pricingId: 1 }],
      salePrices: [{ pricingId: 2 }],
      loanPrices: [{ pricingId: 3 }],
      availableFinanceModes: ['Lease']
    };

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    spyOn<any>(component, 'persistCampaignResolvedPricings');
    spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    mockPricingModificationService.updatePricings.and.returnValue(of({}));
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(mockData);

    component['onSubmit']();

    expect(mockPricingModificationService.updatePricings).toHaveBeenCalled();
    expect(component['persistCampaignResolvedPricings']).toHaveBeenCalledWith(
      mockData.pricings, mockData.salePrices, mockData.loanPrices, mockData.availableFinanceModes
    );
    expect(component['handleApiResponse']).toHaveBeenCalled();
  });

  it('should call persistCampaignResolvedPricings with undefined values if getCampaignMarketplaceModify returns undefined', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    spyOn<any>(component, 'persistCampaignResolvedPricings');
    spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    mockPricingModificationService.updatePricings.and.returnValue(of({}));
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(undefined);

    component['onSubmit']();

    expect(component['persistCampaignResolvedPricings']).toHaveBeenCalledWith(undefined, undefined, undefined, undefined);
  });

  it('should open error dialog if deletePricings fails', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = true;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    const error = { message: 'Delete error' };
    spyOn<any>(component, 'openDialog');
    mockPricingModificationService.deletePricings.and.returnValue({
      subscribe: (_: any) => _.error(error)
    } as any);

    component['onSubmit']();

    expect(component['openDialog']).toHaveBeenCalledWith('Delete error');
  });

  it('should open error dialog if updatePricings fails', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    spyOn<any>(component, 'openDialog');
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue({});
    const error = { message: 'Update error' };
    mockPricingModificationService.updatePricings.and.returnValue({
      subscribe: (_: any) => _.error(error)
    } as any);

    component['onSubmit']();

    expect(component['openDialog']).toHaveBeenCalledWith('Update error');
  });
});
