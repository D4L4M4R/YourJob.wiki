// add this import (ya lo tienes arriba, lo dejo por claridad)
// import { PopupService } from '../popup-global-info/popup-service.service';

describe('MarketplaceImagesComponent', () => {
  let component: MarketplaceImagesComponent;
  const mockImagesModificationService = jasmine.createSpyObj('CampaignModificationService',
    ['deleteImages', 'updateMarketplaceImages', 'setCurrentFormImage', 'setFormStatus']);
  const mockMarketImagesService: any = jasmine.createSpyObj([
    'getCampaignMarketplaceModify', 'setImages', 'getMarkeplaceImagesDetailConfig'
  ]);

  // NEW: popup service spy declared here to be provided in the initial module config
  let popupSvcMock: jasmine.SpyObj<PopupService>;

  @Component({
    selector: 'pm-customization-same-different',
    template: '<p>Mock</p>'
  })
  class MockCustomizationSameDifferent {
    @Input() mainForm!: FormGroup;
    @Input() disabled!: boolean;
    @Input() dataType!: EnumDataType;
    @Input() sameDataAsGlobals: boolean = true;
  }

  mockImagesModificationService.deleteImages.and.returnValue(of({ status: EnumStatusApiCall.OK, message: "response" }));
  mockMarketImagesService.getMarkeplaceImagesDetailConfig.and.returnValue(
    new CampaignMarketplaceDetailConfig({
      images: [
        { id: "1245" } as ImageDetail
      ]
    } as CampaignMarketplaceDetail)
  );
  mockMarketImagesService.getCampaignMarketplaceModify.and.returnValue({
    pricings: undefined,
    salePrices: undefined,
    loanPrices: undefined,
    images: [{ id: "1234" }],
    availableFinanceModes: undefined
  } as CampaignMarketplaceModify);

  let fixture: ComponentFixture<MarketplaceImagesComponent>;
  let mockDialog: any;

  beforeEach(() => {
    // NEW: create the popup service spy before configuring the module
    popupSvcMock = jasmine.createSpyObj<PopupService>('PopupService', ['openPopup']);

    mockMarketImagesService.getMarkeplaceImagesDetailConfig.and.returnValue(
      new CampaignMarketplaceDetailConfig({
        images: [{ id: "1245" } as ImageDetail]
      } as CampaignMarketplaceDetail)
    );
    mockImagesModificationService.updateMarketplaceImages.and.returnValue(of({ status: EnumStatusApiCall.OK, message: "response" }));

    const activatedRouteStub = {
      paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
      parent: { parent: { parent: {
        data: of({
          resolvedData: {
            campaignDetail: {
              id: 1, vat: 21, currency: 'EUR',
              pricings: [], loanPrices: [], salePrices: [],
              draft: false, campaignMarketplaces: [],
              i18NItems: [{ car: { images: [{} as ImageDetail], otherImages: undefined } as CarDetail } as I18NitemDetail]
            },
            masterData: { /* no usado en estos tests */ }
          }
        })
      } } }
    };

    ComponentTestBase.configureTestingModule(
      [MarketplaceImagesComponent, MockCustomizationSameDifferent],
      [
        { provide: MarketImagesService, useValue: mockMarketImagesService },
        { provide: ImagesModificationService, useValue: mockImagesModificationService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
        // NEW: provide PopupService here, once
        { provide: PopupService, useValue: popupSvcMock },
      ]
    );

    mockDialog = TestBed.inject(MatDialog);
    fixture = TestBed.createComponent(MarketplaceImagesComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  // ... tus tests existentes arriba se mantienen sin cambios ...

  // ===== Helpers / private-ish methods tests (no reconfigurar TestBed aquí) =====
  describe('MarketplaceImagesComponent – modal & init helpers', () => {
    it('openModal should call popup service and, on selection, init data and reset status', () => {
      const globalImages: ImageDetail[] = [{ id: 'g1' } as ImageDetail, { id: 'g2' } as ImageDetail];
      (component as any).campaignImages = globalImages;

      const selectedImages: ImageDetail[] = [{ id: 'sel1' } as ImageDetail];
      popupSvcMock.openPopup.and.returnValue(of(selectedImages));

      const spyInit = spyOn<any>(component, 'initImagesData').and.callThrough();
      const spyReset = spyOn<any>(component, 'resetStatus').and.callThrough();

      const event = { target: { getBoundingClientRect: () => ({ left: 123 }) } } as unknown as MouseEvent;

      component.openModal(event);

      expect(popupSvcMock.openPopup).toHaveBeenCalledWith('Global images', globalImages, 150, 123);
      expect(spyInit).toHaveBeenCalledWith(selectedImages);
      expect(spyReset).toHaveBeenCalled();
    });

    it('initializeMarketplaceDetail should set sameImagesAsGlobals=false and init images when config has images', () => {
      component.marketplaceId = 'ANY';
      const spyInit = spyOn<any>(component, 'initImagesData').and.callThrough();

      (component as any).initializeMarketplaceDetail();

      expect(component.sameImagesAsGlobals).toBeFalse();
      expect(spyInit).toHaveBeenCalledTimes(1);
    });

    it('initializeMarketplaceDetail should set sameImagesAsGlobals=true when config has no images', () => {
      const marketImagesSvc = TestBed.inject(MarketImagesService) as any;
      marketImagesSvc.getMarkeplaceImagesDetailConfig.and.returnValue(
        new CampaignMarketplaceDetailConfig({ images: [] } as any)
      );
      component.marketplaceId = 'ANY';
      const spyInit = spyOn<any>(component, 'initImagesData').and.callThrough();

      (component as any).initializeMarketplaceDetail();

      expect(component.sameImagesAsGlobals).toBeTrue();
      expect(spyInit).not.toHaveBeenCalled();
    });

    it('initImagesData should patch form items when images are provided', () => {
      const inputImages: ImageDetail[] = [
        { id: 'i1', urlStorage: 'u', date: '', statusImage: '', countrySource: '', countryImageId: '', description: '', view: '', urlCountry: '', tags: [] } as any,
        { id: 'i2' } as any,
      ];

      (component as any).initImagesData(inputImages);

      const items = component.items as ImageDetailItem[];
      expect(items).toBeTruthy();
      expect(items.length).toBe(2);
      expect(items[0].id).toBe('i1');
      expect(items[1].id).toBe('i2');
    });

    it('initImagesData with empty/undefined should reset form to items: []', () => {
      (component as any).initImagesData([]);
      expect(component.mainForm.get('items')?.value).toEqual([]);

      (component as any).initImagesData(undefined);
      expect(component.mainForm.get('items')?.value).toEqual([]);
    });
  });
});
