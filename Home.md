describe('onSubmit', () => {
  beforeEach(() => {
    component.marketplaceId = 'mp1';
    component.campaignDetail = {
      id: 1,
      countrySource: 'ES',
      draft: false
    } as any;
  });

  it('should do nothing if marketplaceId is undefined', () => {
    component.marketplaceId = undefined;
    const updateSpy = spyOn(mockCampaignModificationService, 'updatePricings');
    component.onSubmit();
    expect(updateSpy).not.toHaveBeenCalled();
  });

  it('should return if checkValidData() returns false', () => {
    spyOn(component as any, 'checkValidData').and.returnValue(false);
    const updateSpy = spyOn(mockCampaignModificationService, 'updatePricings');
    const deleteSpy = spyOn(mockCampaignModificationService, 'deletePricings');

    component.onSubmit();

    expect(updateSpy).not.toHaveBeenCalled();
    expect(deleteSpy).not.toHaveBeenCalled();
  });

  it('should call deletePricings and clear marketplace prices if samePricesAsGlobals is true', () => {
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.samePricesAsGlobals = true;

    spyOn(mockCampaignModificationService, 'deletePricings').and.returnValue(of({}));

    component.onSubmit();

    const cm = component.campaignDetailResolved?.campaignDetail?.campaignMarketplaces?.find(m => m.marketplaceId === 'mp1');
    expect(cm).toBeDefined();
    expect(cm?.pricings).toBeUndefined();
    expect(cm?.salePrices).toBeUndefined();
    expect(cm?.loanPrices).toBeUndefined();
  });

  it('should call updatePricings and persist data if samePricesAsGlobals is false', () => {
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.samePricesAsGlobals = false;

    const mockPricingData = {
      pricings: [{ pricingId: 1 }],
      loanPrices: [{ pricingId: 2 }],
      salePrices: [{ pricingId: 3 }],
      availableFinanceModes: ['Cash']
    };

    spyOn(marketPricingsService, 'getCampaignMarketplaceModify').and.returnValue(mockPricingData);
    spyOn(mockCampaignModificationService, 'updatePricings').and.returnValue(of({}));

    component.onSubmit();

    const cm = component.campaignDetailResolved?.campaignDetail?.campaignMarketplaces?.find(m => m.marketplaceId === 'mp1');
    expect(cm).toBeDefined();
    expect(cm?.pricings).toEqual(mockPricingData.pricings);
    expect(cm?.salePrices).toEqual(mockPricingData.salePrices);
    expect(cm?.loanPrices).toEqual(mockPricingData.loanPrices);
    expect(cm?.availableFinanceModes).toEqual(mockPricingData.availableFinanceModes);
  });

  it('should fallback to empty data if getCampaignMarketplaceModify returns undefined', () => {
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.samePricesAsGlobals = false;

    spyOn(mockCampaignModificationService, 'updatePricings').and.returnValue(of({}));
    spyOn(marketPricingsService, 'getCampaignMarketplaceModify').and.returnValue(undefined);

    component.onSubmit();

    const cm = component.campaignDetailResolved?.campaignDetail?.campaignMarketplaces?.find(m => m.marketplaceId === 'mp1');
    expect(cm).toBeDefined();
    expect(cm?.pricings).toBeUndefined();
    expect(cm?.salePrices).toBeUndefined();
    expect(cm?.loanPrices).toBeUndefined();
    expect(cm?.availableFinanceModes).toBeUndefined();
  });

  it('should open error dialog if deletePricings fails', () => {
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.samePricesAsGlobals = true;

    const error = { message: 'Delete error' };
    spyOn(mockCampaignModificationService, 'deletePricings').and.returnValue({
      subscribe: ({ error }: any) => error(error)
    } as any);

    const dialog = TestBed.inject(MatDialog);
    const dialogSpy = spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

    component.onSubmit();

    expect(dialogSpy).toHaveBeenCalled();
  });

  it('should open error dialog if updatePricings fails', () => {
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.samePricesAsGlobals = false;

    spyOn(marketPricingsService, 'getCampaignMarketplaceModify').and.returnValue({});
    const error = { message: 'Update error' };
    spyOn(mockCampaignModificationService, 'updatePricings').and.returnValue({
      subscribe: ({ error }: any) => error(error)
    } as any);

    const dialog = TestBed.inject(MatDialog);
    const dialogSpy = spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

    component.onSubmit();

    expect(dialogSpy).toHaveBeenCalled();
  });
});
