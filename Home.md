describe('onSubmit', () => {
  it('should do nothing if marketplaceId is undefined', () => {
    component.marketplaceId = undefined;

    const checkSpy = spyOn<any>(component, 'checkValidData');
    component['onSubmit']();

    expect(checkSpy).not.toHaveBeenCalled();
  });

  it('should return if checkValidData returns false', () => {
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

  it('should call updatePricings if samePricesAsGlobals is false', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    const mockData = {
      pricings: [{ pricingId: 1 }],
      salePrices: [{ pricingId: 2 }],
      loanPrices: [{ pricingId: 3 }],
      availableFinanceModes: ['Cash']
    };

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    spyOn<any>(component, 'persistCampaignResolvedPricings');
    spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(mockData);
    mockPricingModificationService.updatePricings.and.returnValue(of({}));

    component['onSubmit']();

    expect(mockPricingModificationService.updatePricings).toHaveBeenCalled();
    expect(component['persistCampaignResolvedPricings']).toHaveBeenCalledWith(
      mockData.pricings,
      mockData.salePrices,
      mockData.loanPrices,
      mockData.availableFinanceModes
    );
    expect(component['handleApiResponse']).toHaveBeenCalled();
  });

  it('should persist undefined values if getCampaignMarketplaceModify returns undefined', () => {
    component.marketplaceId = 'mp1';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES', draft: false } as any;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    spyOn<any>(component, 'persistCampaignResolvedPricings');
    spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(undefined);
    mockPricingModificationService.updatePricings.and.returnValue(of({}));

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
    mockPricingModificationService.deletePricings.and.callFake(() => {
      return { subscribe: ({ error }: any) => error(error) } as any;
    });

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
    mockPricingModificationService.updatePricings.and.callFake(() => {
      return { subscribe: ({ error }: any) => error(error) } as any;
    });

    component['onSubmit']();

    expect(component['openDialog']).toHaveBeenCalledWith('Update error');
  });
});
