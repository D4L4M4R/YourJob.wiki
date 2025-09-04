He dejado el fichero de tests así:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { MarketplaceImagesComponent } from './marketplace-images.component';
import { ActivatedRoute } from '@angular/router';
import { CampaignDetail, CampaignMarketplaceDetail, CampaignMarketplaceModify, CarDetail, I18NitemDetail, ImageDetail } from 'src/app/campaign-modification/campaign-detail';
import { MarketImagesService } from '../market-images.service';
import { of } from 'rxjs';
import { EnumStatusApiCall } from 'src/app/enums/enumStatusApiCall';
import { ImagesModificationService } from '../../images-modification.service';
import { CampaignDetailResolved } from 'src/app/campaign-modification/CampaignDetailResolved';
import { MatDialog } from '@angular/material/dialog';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { Component, Input } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { EnumDataType } from 'src/app/enums/enumDataType';
import { TabType } from 'src/app/campaign-modification/campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { ComponentTestBase } from 'src/app/testing/componentTestBase';
import { ImageDetailItem } from '../../ImageDetailItem';
import { PopupService } from '../popup-global-info/popup-service.service';

describe('MarketplaceImagesComponent', () => {
  let component: MarketplaceImagesComponent;
  const mockImagesModificationService = jasmine.createSpyObj('CampaignModificationService',
    ['deleteImages', 'updateMarketplaceImages', 'setCurrentFormImage', 'setFormStatus']);
  const mockMarketImagesService: any = jasmine.createSpyObj([
    'getCampaignMarketplaceModify', 'setImages', 'getMarkeplaceImagesDetailConfig'
  ]);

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
        {
          id: "1245",
        } as ImageDetail
      ]
    } as CampaignMarketplaceDetail)
  );
  mockMarketImagesService.getCampaignMarketplaceModify.and.returnValue({
    pricings: undefined,
    salePrices: undefined,
    loanPrices: undefined,
    images: [
      {
        id: "1234"
      }
    ],
    availableFinanceModes: undefined
  } as CampaignMarketplaceModify);

  let fixture: ComponentFixture<MarketplaceImagesComponent>;
  let mockDialog: any;

  beforeEach(() => {
    mockMarketImagesService.getMarkeplaceImagesDetailConfig.and.returnValue(
      new CampaignMarketplaceDetailConfig({
        images: [
          {
            id: "1245",
          } as ImageDetail
        ]
      } as CampaignMarketplaceDetail)
    );
    mockImagesModificationService.updateMarketplaceImages.and.returnValue(of({ status: EnumStatusApiCall.OK, message: "response" }));
    const activatedRouteStub = {
      paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
      parent: {
        parent: {
          parent: {
            data: of({
              resolvedData: {
                campaignDetail: {
                  id: 1,
                  vat: 21,
                  currency: 'EUR',
                  pricings: [],
                  loanPrices: [],
                  salePrices: [],
                  draft: false,
                  campaignMarketplaces: [],
                  i18NItems: [
                    {
                      car: {
                        images: [{

                        } as ImageDetail],
                        otherImages: undefined,
                      } as CarDetail
                    } as I18NitemDetail
                  ]
                },
                masterData: {
                  [TabType.Metadata]: [
                    {
                      field: FieldType[FieldType.mileage_unit_of_measure],
                      code: 'KM',
                      tenant: 'any',
                      value: 'Kilómetros',
                      id: '1'
                    }
                  ]
                }
              }
            })
          }
        }
      }
    };

    ComponentTestBase.configureTestingModule(
      [MarketplaceImagesComponent, MockCustomizationSameDifferent],
      [
        { provide: MarketImagesService, useValue: mockMarketImagesService },
        { provide: ImagesModificationService, useValue: mockImagesModificationService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
      ]
    );
    mockDialog = TestBed.inject(MatDialog);
    fixture = TestBed.createComponent(MarketplaceImagesComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('call to delete when select images as global', () => {
    //Arrange  
    //let mockSubject = new Subject<any>();
    let serviceReturnObject = new CampaignMarketplaceModify();
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.marketplaceId = "LDA";
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.campaignDetail.id = "1";
    component.sameImagesAsGlobals = true;
    fixture.detectChanges();
    //Act -> on init 
    component.onSubmit();
    //Assert
    expect(mockImagesModificationService.deleteImages).toHaveBeenCalled();

  });

  it('call to put when select different images as global', () => {
    //Arrange  
    let serviceReturnObject = new CampaignMarketplaceModify();
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    component.marketplaceId = "LDA";
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.campaignDetail.id = "1";
    component.sameImagesAsGlobals = false;
    fixture.detectChanges();

    //Act -> on init 
    component.onSubmit();
    //Assert
    expect(mockImagesModificationService.updateMarketplaceImages).toHaveBeenCalled();

  });

  it('canDeactivate should open dialog with dirty form', () => {
    component.mainForm.markAsDirty();
    component.mainForm.enable;
    component.canDeactivate();
    expect(mockDialog.open).toHaveBeenCalled();
  });

  it('onSubmit -> checkValidData false should open dialog', () => {
    component.sameImagesAsGlobals = false;
    if (component.campaignMarketplaceDetailConfig)
      component.campaignMarketplaceDetailConfig.images = [];
    component.onSubmit();
    expect(mockDialog.open).toHaveBeenCalled();
  });

  it('onSubmit -> checkValidData false (with no images) should open dialog', () => {
    component.sameImagesAsGlobals = false;
    component.marketplaceId = "CMS";
    component.campaignMarketplaceDetailConfig = new CampaignMarketplaceDetailConfig(
      {
        marketplaceId: undefined,
        status: undefined,
        publicationDate: undefined,
        cancelDate: undefined,
        errorDetail: undefined,
        externalId: undefined,
        pricings: undefined,
        salePrices: undefined,
        loanPrices: undefined,
        images: [],
        availableFinanceModes: undefined,
        metadata: undefined
      } as CampaignMarketplaceDetail
    );
    component.onSubmit();
    expect(mockDialog.open).toHaveBeenCalled();
  });


  it('onSubmit with reload should call persistCampaignResolvedImages', () => {
    component.marketplaceId = "CMS";
    component.sameImagesAsGlobals = true;
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.campaignDetail.id = "11";
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);
    var persistSpy = spyOn(component as any, 'persistCampaignResolvedImages');

    //act
    component.onSubmit();

    //assert
    expect(persistSpy).toHaveBeenCalled();
  });

  it('onSubmit with reload should call persistCampaignResolvedImages for real with match marketplaceid', () => {
    component.campaignDetailResolved = new CampaignDetailResolved();
    component.campaignDetailResolved!.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.marketplaceId = "CMS";
    component.campaignDetailResolved!.campaignDetail.campaignMarketplaces = [
      {
        marketplaceId: component.marketplaceId,
        images: undefined,
        externalId: '',
        metadata: undefined
      } as CampaignMarketplaceDetail
    ];
    component.sameImagesAsGlobals = true;
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    //act
    component.onSubmit();

    //assert
    if (component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length > 0 &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images?.length > 0) {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images[0].id).toBe("1234");
    }
    else {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces).toBeDefined();
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length).toBeGreaterThan(0);
    }
  });
  it('onSubmit with reload and no same images should call persistCampaignResolvedImages for real with match marketplaceid', () => {

    component.campaignDetailResolved = new CampaignDetailResolved();
    component.campaignDetailResolved!.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.marketplaceId = "CMS";
    component.campaignDetailResolved!.campaignDetail.campaignMarketplaces = [
      {
        marketplaceId: component.marketplaceId,
        images: undefined,
        externalId: '',
        metadata: undefined
      } as CampaignMarketplaceDetail
    ];
    component.sameImagesAsGlobals = false;
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    //act
    component.onSubmit();

    //assert
    if (component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length > 0 &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images?.length > 0) {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images[0].id).toBe("1234");
    }
    else {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces).toBeDefined();
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length).toBeGreaterThan(0);
    }
  });


  it('onSubmit with reload should call persistCampaignResolvedImages for real with other marketplace', () => {
    component.campaignDetailResolved = new CampaignDetailResolved();
    component.campaignDetailResolved!.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.marketplaceId = "CMS";
    component.campaignDetailResolved!.campaignDetail.campaignMarketplaces = [
      {
        marketplaceId: "OTHER",
        images: undefined,
        externalId: '',
        metadata: undefined
      } as CampaignMarketplaceDetail
    ];
    component.sameImagesAsGlobals = true;
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    //act
    component.onSubmit();

    //assert
    if (component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length > 0 &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images?.length > 0) {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images[0].id).toBe("1234");
    }
    else {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces).toBeDefined();
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length).toBeGreaterThan(0);
    }

  });

  it('onSubmit with real checkvaliddata', () => {
    component.marketplaceId = "CMS";
    component.sameImagesAsGlobals = false;
    //act
    component.onSubmit();

    //assert    
    expect(mockDialog.open).toHaveBeenCalled();

  });

  it('onSubmit with sameImagesAsGlobals true should checkvaliddata no dialog', () => {
    component.marketplaceId = "CMS";
    component.sameImagesAsGlobals = true;
    //act
    component.onSubmit();

    //assert    
    expect(mockMarketImagesService.getCampaignMarketplaceModify).toHaveBeenCalled();

  });

  it('onSubmit with reload should call persistCampaignResolvedImages for real with no marketplaces set', () => {

    component.campaignDetailResolved = new CampaignDetailResolved();
    component.campaignDetailResolved!.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.marketplaceId = "CMS";
    //component.campaignDetailResolved!.campaignDetail.campaignMarketplaces = undefined;
    component.sameImagesAsGlobals = true;
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    //act
    component.onSubmit();

    //assert
    if (component.campaignDetailResolved.campaignDetail.campaignMarketplaces &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces.length > 0 &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images &&
      component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images?.length > 0) {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces![0].images[0].id).toBe("1234");
    }
    else {
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces).toBeDefined();
      expect(component.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length).toBeGreaterThan(0);
    }
  });

  it('onSubmit with reload should call initImagesData', () => {
    component.sameImagesAsGlobals = false;
    component.marketplaceId = "CMS";
    component.campaignDetail = new CampaignDetail("", "", "", true, "", undefined, undefined, "", 1, undefined, 1, "", undefined, undefined, "", "", undefined);
    component.campaignDetail.id = "11";
    spyOn(component as any, 'checkValidData').and.returnValue(true);
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    //act
    component.onSubmit();

    //assert
    expect(mockImagesModificationService.updateMarketplaceImages).toHaveBeenCalled();
  });

  it('onImagesAvailableChange with images should call initImagesData', () => {
    var spy = spyOn(component as any, 'initImagesData');
    component.marketplaceId = "CMS";
    component.campaignMarketplaceDetailConfig = new CampaignMarketplaceDetailConfig({
      images: [
        {
          id: "1245",
        } as ImageDetail
      ]
    } as CampaignMarketplaceDetail);
    //act
    component.onImagesAvailableChange();
    //assert
    expect(spy).toHaveBeenCalledTimes(1);

  });

  it('onUseGlobal should set sameImagesAsGlobals ', () => {
    var spy = spyOn(component as any, 'onImagesAvailableChange');
    //act
    component.onUseGlobal(true);

    //assert
    expect(component.sameImagesAsGlobals).toBe(true);
    expect(spy).toHaveBeenCalledTimes(1);

  });

  describe('MarketplaceImagesComponent – modal & init helpers', () => {
    let popupSvcMock: jasmine.SpyObj<PopupService>;

    beforeEach(() => {
      // Create and provide a PopupService mock
      popupSvcMock = jasmine.createSpyObj<PopupService>('PopupService', ['openPopup']);

      // Reconfigure TestBed to add the PopupService mock (ComponentTestBase merges providers)
      ComponentTestBase.configureTestingModule(
        [], // no extra declarations
        [
          { provide: PopupService, useValue: popupSvcMock },
        ]
      );

      // Recreate fixture/component so the new provider is used
      fixture = TestBed.createComponent(MarketplaceImagesComponent);
      component = fixture.componentInstance;
      fixture.detectChanges();
    });

    it('openModal should call popup service and, on selection, init data and reset status', () => {
      // Arrange: component has some global campaign images
      const globalImages: ImageDetail[] = [
        { id: 'g1' } as ImageDetail,
        { id: 'g2' } as ImageDetail,
      ];
      (component as any).campaignImages = globalImages;

      // Popup returns a selection (simulate user selecting one image)
      const selectedImages: ImageDetail[] = [{ id: 'sel1' } as ImageDetail];
      popupSvcMock.openPopup.and.returnValue(of(selectedImages));

      // Spy on helpers invoked on popup result
      const spyInit = spyOn<any>(component, 'initImagesData').and.callThrough();
      const spyReset = spyOn<any>(component, 'resetStatus').and.callThrough();

      // Fake mouse event target with a getBoundingClientRect
      const event = {
        target: {
          getBoundingClientRect: () => ({ left: 123 }),
        },
      } as unknown as MouseEvent;

      // Act
      component.openModal(event);

      // Assert: popup called with expected title and data
      expect(popupSvcMock.openPopup).toHaveBeenCalledWith(
        'Global images',
        globalImages,
        150,
        123
      );
      // And the selection triggers init + reset
      expect(spyInit).toHaveBeenCalledWith(selectedImages);
      expect(spyReset).toHaveBeenCalled();
    });

    it('initializeMarketplaceDetail should set sameImagesAsGlobals=false and init images when config has images', () => {
      // Arrange: marketplace id present and service returns config WITH images (already set in top-level beforeEach)
      component.marketplaceId = 'ANY';
      const spyInit = spyOn<any>(component, 'initImagesData').and.callThrough();

      // Act
      (component as any).initializeMarketplaceDetail();

      // Assert
      expect(component.sameImagesAsGlobals).toBeFalse();
      expect(spyInit).toHaveBeenCalledTimes(1);
    });

    it('initializeMarketplaceDetail should set sameImagesAsGlobals=true when config has no images', () => {
      // Arrange: change MarketImagesService to return config WITHOUT images
      const marketImagesSvc = TestBed.inject(MarketImagesService) as any;
      marketImagesSvc.getMarkeplaceImagesDetailConfig.and.returnValue(
        new CampaignMarketplaceDetailConfig({
          images: [],
        } as any)
      );
      component.marketplaceId = 'ANY';
      const spyInit = spyOn<any>(component, 'initImagesData').and.callThrough();

      // Act
      (component as any).initializeMarketplaceDetail();

      // Assert
      expect(component.sameImagesAsGlobals).toBeTrue();
      expect(spyInit).not.toHaveBeenCalled();
    });

    it('initImagesData should patch form items when images are provided', () => {
      // Arrange
      const inputImages: ImageDetail[] = [
        { id: 'i1', urlStorage: 'u', date: '', statusImage: '', countrySource: '', countryImageId: '', description: '', view: '', urlCountry: '', tags: [] } as any,
        { id: 'i2' } as any,
      ];

      // Act
      (component as any).initImagesData(inputImages);

      // Assert: items are mapped into ImageDetailItem[] in the form
      const items = component.items as ImageDetailItem[];
      expect(items).toBeTruthy();
      expect(items.length).toBe(2);
      expect(items[0].id).toBe('i1');
      expect(items[1].id).toBe('i2');
    });

    it('initImagesData with empty/undefined should reset form to items: []', () => {
      // Act: empty array
      (component as any).initImagesData([]);
      expect(component.mainForm.get('items')?.value).toEqual([]);

      // Act: undefined
      (component as any).initImagesData(undefined);
      expect(component.mainForm.get('items')?.value).toEqual([]);
    });
  });

});


y me da estos errores:

[MarketplaceImagesComponent](http://localhost:9876/context.html?spec=MarketplaceImagesComponent) > [MarketplaceImagesComponent – modal & init helpers](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers) > [initImagesData with empty/undefined should reset form to items: []](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers%20initImagesData%20with%20empty%2Fundefined%20should%20reset%20form%20to%20items%3A%20%5B%5D)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at ComponentTestBase.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/src/app/testing/componentTestBase.ts:93:17)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/images-modification/per-channel/marketplace-images/marketplace-images.component.spec.ts:427:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
[MarketplaceImagesComponent](http://localhost:9876/context.html?spec=MarketplaceImagesComponent) > [MarketplaceImagesComponent – modal & init helpers](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers) > [initializeMarketplaceDetail should set sameImagesAsGlobals=false and init images when config has images](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers%20initializeMarketplaceDetail%20should%20set%20sameImagesAsGlobals%3Dfalse%20and%20init%20images%20when%20config%20has%20images)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at ComponentTestBase.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/src/app/testing/componentTestBase.ts:93:17)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/images-modification/per-channel/marketplace-images/marketplace-images.component.spec.ts:427:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
[MarketplaceImagesComponent](http://localhost:9876/context.html?spec=MarketplaceImagesComponent) > [MarketplaceImagesComponent – modal & init helpers](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers) > [initializeMarketplaceDetail should set sameImagesAsGlobals=true when config has no images](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers%20initializeMarketplaceDetail%20should%20set%20sameImagesAsGlobals%3Dtrue%20when%20config%20has%20no%20images)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at ComponentTestBase.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/src/app/testing/componentTestBase.ts:93:17)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/images-modification/per-channel/marketplace-images/marketplace-images.component.spec.ts:427:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
[MarketplaceImagesComponent](http://localhost:9876/context.html?spec=MarketplaceImagesComponent) > [MarketplaceImagesComponent – modal & init helpers](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers) > [initImagesData should patch form items when images are provided](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers%20initImagesData%20should%20patch%20form%20items%20when%20images%20are%20provided)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at ComponentTestBase.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/src/app/testing/componentTestBase.ts:93:17)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/images-modification/per-channel/marketplace-images/marketplace-images.component.spec.ts:427:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
[MarketplaceImagesComponent](http://localhost:9876/context.html?spec=MarketplaceImagesComponent) > [MarketplaceImagesComponent – modal & init helpers](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers) > [openModal should call popup service and, on selection, init data and reset status](http://localhost:9876/context.html?spec=MarketplaceImagesComponent%20MarketplaceImagesComponent%20%E2%80%93%20modal%20%26%20init%20helpers%20openModal%20should%20call%20popup%20service%20and%2C%20on%20selection%2C%20init%20data%20and%20reset%20status)
Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at ComponentTestBase.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/src/app/testing/componentTestBase.ts:93:17)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/images-modification/per-channel/marketplace-images/marketplace-images.component.spec.ts:427:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.