describe('onSubmit', () => {
  it('should do nothing if marketplaceId is undefined', () => {
    component.marketplaceId = undefined;

    const spy = spyOn<any>(component, 'checkValidData');
    component.onSubmit();

    expect(spy).not.toHaveBeenCalled();
  });

  it('should return if checkValidData() returns false', () => {
    component.marketplaceId = 'mp1';
    spyOn<any>(component, 'checkValidData').and.returnValue(false);

    component.onSubmit();

    expect(pricingModificationService.updatePricings).not.toHaveBeenCalled();
    expect(pricingModificationService.deletePricings).not.toHaveBeenCalled();
  });

  it('should call deletePricings if samePricesAsGlobals is true', () => {
    component.marketplaceId = 'mp1';
    component.campaignDetail = {
      id: 1,
      countrySource: 'ES',
      draft: false
    } as any;

    component.samePricesAsGlobals = true;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    const persistSpy = spyOn<any>(component, 'persistCampaignResolvedPricings');
    const handleApiSpy = spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    pricingModificationService.deletePricings.and.returnValue(of({}));

    component.onSubmit();

    expect(pricingModificationService.deletePricings).toHaveBeenCalled();
    expect(handleApiSpy).toHaveBeenCalled();
    expect(persistSpy).toHaveBeenCalledWith(undefined, undefined, undefined, undefined);
  });

  it('should call updatePricings if samePricesAsGlobals is false and data is valid', () => {
    component.marketplaceId = 'mp1';
    component.campaignDetail = {
      id: 1,
      countrySource: 'ES',
      draft: false
    } as any;
    component.samePricesAsGlobals = false;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    const mockPricingData = {
      pricings: [{ pricingId: 1 }],
      loanPrices: [{ pricingId: 2 }],
      salePrices: [{ pricingId: 3 }],
      availableFinanceModes: ['Cash']
    };
    marketPricingsService.getCampaignMarketplaceModify.and.returnValue(mockPricingData);

    const persistSpy = spyOn<any>(component, 'persistCampaignResolvedPricings');
    const handleApiSpy = spyOn<any>(component, 'handleApiResponse').and.returnValue(true);

    pricingModificationService.updatePricings.and.returnValue(of({}));

    component.onSubmit();

    expect(pricingModificationService.updatePricings).toHaveBeenCalled();
    expect(persistSpy).toHaveBeenCalledWith(
      mockPricingData.pricings,
      mockPricingData.salePrices,
      mockPricingData.loanPrices,
      mockPricingData.availableFinanceModes
    );
    expect(handleApiSpy).toHaveBeenCalled();
  });

  it('should persist empty data if getCampaignMarketplaceModify returns undefined after update', () => {
    component.marketplaceId = 'mp1';
    component.campaignDetail = {
      id: 1,
      countrySource: 'ES',
      draft: false
    } as any;
    component.samePricesAsGlobals = false;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    marketPricingsService.getCampaignMarketplaceModify.and.returnValue({}); // initially valid
    pricingModificationService.updatePricings.and.returnValue(of({}));
    spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
    const persistSpy = spyOn<any>(component, 'persistCampaignResolvedPricings');

    // Simulate undefined returned in the second call
    marketPricingsService.getCampaignMarketplaceModify
      .withArgs('mp1')
      .and.returnValues({}, undefined);

    component.onSubmit();

    expect(persistSpy).toHaveBeenCalledWith(undefined, undefined, undefined, undefined);
  });

  it('should call openDialog with error message if deletePricings fails', () => {
    component.marketplaceId = 'mp1';
    component.campaignDetail = {
      id: 1,
      countrySource: 'ES',
      draft: false
    } as any;
    component.samePricesAsGlobals = true;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    const dialogSpy = spyOn<any>(component, 'openDialog');

    const error = { message: 'Delete error' };
    pricingModificationService.deletePricings.and.returnValue(of().pipe(() => { throw error }));

    pricingModificationService.deletePricings.and.returnValue({
      subscribe: ({ error }: any) => error(error)
    } as any);

    component.onSubmit();

    expect(dialogSpy).toHaveBeenCalledWith('Delete error');
  });

  it('should call openDialog with error message if updatePricings fails', () => {
    component.marketplaceId = 'mp1';
    component.campaignDetail = {
      id: 1,
      countrySource: 'ES',
      draft: false
    } as any;
    component.samePricesAsGlobals = false;

    spyOn<any>(component, 'checkValidData').and.returnValue(true);
    const dialogSpy = spyOn<any>(component, 'openDialog');

    const error = { message: 'Update error' };
    marketPricingsService.getCampaignMarketplaceModify.and.returnValue({});
    pricingModificationService.updatePricings.and.returnValue({
      subscribe: ({ error }: any) => error(error)
    } as any);

    component.onSubmit();

    expect(dialogSpy).toHaveBeenCalledWith('Update error');
  });
});
