// ===== Extra tests for openModal, initializeMarketplaceDetail and initImagesData =====

import { PopupService } from '../popup-global-info/popup-service.service';
import { of } from 'rxjs';
import { ImageDetail } from 'src/app/campaign-modification/campaign-detail';
import { ImageDetailItem } from '../../ImageDetailItem';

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
