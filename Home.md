describe('onSubmit', () => {
  let component: MarketplacePricingsComponent;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;
  let pricingServiceMock: any;
  let marketPricingsServiceMock: any;

  beforeEach(() => {
    pricingServiceMock = {
      deletePricings: jest.fn(),
      updatePricings: jest.fn()
    };

    marketPricingsServiceMock = {
      getCampaignMarketplaceModify: jest.fn()
    };

    TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent],
      providers: [
        { provide: PricingService, useValue: pricingServiceMock },
        { provide: MarketPricingsService, useValue: marketPricingsServiceMock },
        // ...otros mocks necesarios
      ]
    });

    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;
    component.mainForm = new FormGroup({});
    jest.spyOn(component as any, 'checkValidData').mockReturnValue(true);
    jest.spyOn(component as any, 'handleApiResponse').mockReturnValue(true);
    jest.spyOn(component as any, 'persistCampaignResolvedPricings').mockImplementation(() => {});
    jest.spyOn(component as any, 'openDialog').mockImplementation(() => {});
  });

  it('should do nothing if marketplaceId is not defined', () => {
    component.marketplaceId = undefined;
    component.onSubmit();
    expect(pricingServiceMock.deletePricings).not.toHaveBeenCalled();
    expect(pricingServiceMock.updatePricings).not.toHaveBeenCalled();
  });

  it('should do nothing if checkValidData returns false', () => {
    component.marketplaceId = '123';
    jest.spyOn(component as any, 'checkValidData').mockReturnValue(false);
    component.onSubmit();
    expect(pricingServiceMock.deletePricings).not.toHaveBeenCalled();
  });

  it('should call deletePricings when samePricesAsGlobals is true', () => {
    component.marketplaceId = '123';
    component.samePricesAsGlobals = true;
    component.campaignDetail = { id: 1, countrySource: 'ES' } as any;
    component.draft = false;

    const mockObservable = of({});
    pricingServiceMock.deletePricings.mockReturnValue(mockObservable);

    component.onSubmit();

    expect(pricingServiceMock.deletePricings).toHaveBeenCalled();
  });

  it('should call updatePricings when samePricesAsGlobals is false and campaign exists', () => {
    component.marketplaceId = '123';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES' } as any;
    component.draft = false;

    const fakePricings = {
      pricings: [{}],
      salePrices: [{}],
      loanPrices: [{}],
      availableFinanceModes: ['Loan']
    };

    marketPricingsServiceMock.getCampaignMarketplaceModify.mockReturnValue(fakePricings);
    pricingServiceMock.updatePricings.mockReturnValue(of({}));

    component.onSubmit();

    expect(pricingServiceMock.updatePricings).toHaveBeenCalledWith(1, '123', fakePricings, 'ES', false);
  });

  it('should handle error from updatePricings', () => {
    component.marketplaceId = '123';
    component.samePricesAsGlobals = false;
    component.campaignDetail = { id: 1, countrySource: 'ES' } as any;
    component.draft = false;

    const error = { message: 'Error updating' };
    marketPricingsServiceMock.getCampaignMarketplaceModify.mockReturnValue({});
    pricingServiceMock.updatePricings.mockReturnValue(
      new Observable(subscriber => subscriber.error(error))
    );

    const openDialogSpy = jest.spyOn(component as any, 'openDialog');

    component.onSubmit();

    expect(openDialogSpy).toHaveBeenCalledWith('Error updating');
  });
});
