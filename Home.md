Ahora de este componente:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { combineLatestWith, Observable, of, Subscription, tap } from 'rxjs';
import { CampaignDetail, CampaignMarketplaceDetail, ImageDetail, } from 'src/app/campaign-modification/campaign-detail';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { MarketImagesService } from '../market-images.service';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { CanComponentDeactivate } from 'src/app/images-modification/images-modification.guard';
import { AuthService } from 'src/app/core/auth.service';
import { PopupService } from '../popup-global-info/popup-service.service';
import { ActivatedRoute, Data } from '@angular/router';
import { CampaignDetailResolved } from 'src/app/campaign-modification/CampaignDetailResolved';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ImageDetailItem } from '../../ImageDetailItem';
import { EnumDataType } from 'src/app/enums/enumDataType';
import { ImagesModificationService } from '../../images-modification.service';
import { MarketplaceComponentBaseComponent } from 'src/app/campaign-modification/marketplaceComponentBase';
import { FormStatus } from '../../ImagesModificationEntity';

@Component({
  selector: 'pm-marketplace-images',
  templateUrl: './marketplace-images.component.html',
  styleUrls: ['./marketplace-images.component.css']
})
export class MarketplaceImagesComponent extends MarketplaceComponentBaseComponent implements OnInit, OnDestroy, CanComponentDeactivate {
  marketplaceId: string | undefined;
  campaignImages: ImageDetail[] | undefined;

  campaignDetail!: CampaignDetail;
  campaignDetailResolved: CampaignDetailResolved | undefined;

  campaignMarketplaceDetailConfig: CampaignMarketplaceDetailConfig | undefined;
  mainForm!: FormGroup;
  sameImagesAsGlobals: boolean = true;
  subConfirmDialog: Subscription | undefined;
  subItems: Subscription | undefined;
  subModal: Subscription | undefined;
  subSubmit: Subscription | undefined;
  subSubmitDelete: Subscription | undefined;
  subResolvedData: Subscription | undefined;
  currentType: EnumDataType = EnumDataType.Images;
  draft = false;

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private popupService: PopupService,
    private imagesModificationService: ImagesModificationService,
    private route: ActivatedRoute,
    private marketImagesService: MarketImagesService,
    dialog: MatDialog
  ) {
    super(dialog);
  }



  ngOnInit(): void {
    this.mainForm = this.fb.group({
      items: [[]]
    });

    let data = this.route.parent?.parent?.parent?.data ?? of([]);
    this.route.paramMap.pipe(combineLatestWith(data))
      .subscribe(([params, parentData]) => {
        this.campaignDetailResolved = (parentData as Data)['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved) {
          if (this.campaignDetailResolved.error) {
            this.openDialog(this.campaignDetailResolved.error);
          }
          else {
            if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail
              && this.campaignDetailResolved.campaignDetail.i18NItems
              && this.campaignDetailResolved.campaignDetail.i18NItems[0].car) {

              this.campaignDetail = this.campaignDetailResolved.campaignDetail;
              this.draft = this.campaignDetail.draft;
              var car = this.campaignDetailResolved.campaignDetail.i18NItems[0].car;
              this.campaignImages = [...car.images ?? [], ...car.otherImages ?? []];
              this.marketImagesService.setAllMarketplaceImages(this.campaignDetail.campaignMarketplaces, [...car.images ?? [], ...car.otherImages ?? []]);
            }
          }
        }
        //Do it after setting the global campaign info
        const marketplaceIdParam = params.get('marketplaceId');
        if (marketplaceIdParam) {
          this.marketplaceId = marketplaceIdParam;
          this.initializeMarketplaceDetail();
          this.mainForm.markAsPristine();
        }
      })

    this.subItems = this.mainForm.get("items")?.valueChanges.subscribe((images: ImageDetailItem[]) => {
      if (this.marketplaceId) {
        this.marketImagesService.setImages(this.marketplaceId, images);
        this.mainForm.markAsDirty();
      }
    });

    if (!this.authService.hasModificationPermission()) {
      this.mainForm.disable();
    }
  }
  private persistCampaignResolvedImages(imagesParam: ImageDetail[] | undefined) {
    if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail) {
      if (this.campaignDetailResolved.campaignDetail.campaignMarketplaces && this.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length > 0) {
        var cm = this.campaignDetailResolved.campaignDetail.campaignMarketplaces?.find(p => p.marketplaceId == this.marketplaceId);
        if (cm) {
          cm.images = [...imagesParam ?? []];
        } else {
          var cmd = new CampaignMarketplaceDetail();
          cmd.images = [...imagesParam ?? []];
          this.campaignDetailResolved.campaignDetail.campaignMarketplaces.push(cmd);
        }
      } else {
        var cmd = new CampaignMarketplaceDetail();
        cmd.images = [...imagesParam ?? []];
        cmd.marketplaceId = this.marketplaceId;
        this.campaignDetailResolved.campaignDetail.campaignMarketplaces = [cmd];
      }
    }
  }



  ngOnDestroy(): void {
    if (this.subConfirmDialog)
      this.subConfirmDialog.unsubscribe();

    if (this.subItems)
      this.subItems.unsubscribe();

    if (this.subModal)
      this.subModal.unsubscribe();

    if (this.subSubmit)
      this.subSubmit.unsubscribe();

    if (this.subSubmitDelete)
      this.subSubmitDelete.unsubscribe();
  }

  get items(): ImageDetailItem[] {
    return this.mainForm.get("items")?.value as ImageDetailItem[];
  }

  //Available finance modes checks
  onImagesAvailableChange() {
    this.mainForm.markAsDirty();
    if (this.campaignMarketplaceDetailConfig) {
      let mkDetail: CampaignMarketplaceDetailConfig | undefined;

      if (this.marketplaceId) {
        mkDetail = this.marketImagesService.getMarkeplaceImagesDetailConfig(this.marketplaceId);

        if (mkDetail && mkDetail.images && mkDetail.images.length > 0)
          this.initImagesData(mkDetail.images);
      }
    }

    this.resetStatus();
  }

  onUseGlobal(useGlobal: boolean) {
    if (useGlobal) {
      //Reset others checks
      this.onImagesAvailableChange();
      this.mainForm.reset();
    }
    this.sameImagesAsGlobals = useGlobal;
  }

  onSubmit(): void {
    if (!this.marketplaceId) return;

    if (this.checkValidData()) {
      const marketplacesImages = this.marketImagesService.getCampaignMarketplaceModify(this.marketplaceId);

      if (this.sameImagesAsGlobals) {
        this.subSubmitDelete = this.imagesModificationService.deleteImages(this.campaignDetail.id!, this.marketplaceId, this.campaignDetail.countrySource!, true, this.draft).subscribe({
          next: (data) => {
            let reload = false;

            reload = this.handleApiResponse(data, this.mainForm, 'images');

            if (reload)
              this.persistCampaignResolvedImages(undefined);
          },
          error: (error: EntityTrackerError) => this.openDialog(error.message ?? '')
        });
      }
      else {
        if (marketplacesImages) {
          this.subSubmit = this.imagesModificationService.updateMarketplaceImages(this.campaignDetail.id!, this.marketplaceId, marketplacesImages, this.campaignDetail.countrySource!, this.draft).subscribe({
            next: (data) => {
              let reload: boolean = false;

              reload = this.handleApiResponse(data, this.mainForm, 'images');

              if (reload && this.marketplaceId) {
                const marketplacesImages = this.marketImagesService.getCampaignMarketplaceModify(this.marketplaceId);
                if (marketplacesImages) {
                  this.persistCampaignResolvedImages(marketplacesImages.images);
                } else {
                  this.persistCampaignResolvedImages(undefined);
                }
              }
            },
            error: (error: EntityTrackerError) => this.openDialog(error.message ?? '')
          });
        }
      }
    }
    else
      return;
  }
  //Modal to close global information
  openModal(event: MouseEvent): void {
    const buttonRect = (event.target as HTMLElement).getBoundingClientRect();

    let dataToShowInModal: any;
    dataToShowInModal = this.campaignImages;

    this.subModal = this.popupService.openPopup(`Global images`,
      dataToShowInModal,
      150,
      buttonRect.left
    ).subscribe({
      next: (data: any) => {
        this.initImagesData(data as ImageDetail[]);
        this.resetStatus();
      }
    });
  }

  protected checkValidData(): boolean {
    if (!this.sameImagesAsGlobals) {
      if (!this.campaignMarketplaceDetailConfig?.images || this.campaignMarketplaceDetailConfig.images.length == 0) {
        this.openDialog("If you check the 'Different images for this marketplace' option you need to add one image at least.");
        return false;
      }
    }
    return true;
  }

  private initializeMarketplaceDetail() {
    if (this.marketplaceId)
      this.campaignMarketplaceDetailConfig = this.marketImagesService.getMarkeplaceImagesDetailConfig(this.marketplaceId);

    if (this.campaignMarketplaceDetailConfig) {

      //When init, if there are no images use global to show them -> send info to form
      if (this.campaignMarketplaceDetailConfig.images && this.campaignMarketplaceDetailConfig.images.length > 0) {
        this.initImagesData(this.campaignMarketplaceDetailConfig.images);
        this.sameImagesAsGlobals = false;
      } else {
        this.sameImagesAsGlobals = true;
      }
    }
  }

  private initImagesData(images: ImageDetail[] | undefined) {
    if (images && images.length > 0) {
      const imageDetailItemList: ImageDetailItem[] = images.map(
        (image, index) => {
          const item = new ImageDetailItem(
            image.id,
            image.urlStorage,
            image.date,
            image.statusImage,
            image.countrySource,
            image.countryImageId,
            image.description,
            image.view,
            image.urlCountry,
            image.tags,
            index
          );
          return item;
        }
      )
      if (imageDetailItemList && imageDetailItemList.length > 0) {
        this.mainForm.patchValue(
          {
            items: imageDetailItemList
          });
      }
    } else {
      this.mainForm = this.fb.group({
        items: [[]]
      });
    }
  }

  canDeactivate(): Observable<boolean> {
    if (this.mainForm.dirty && !this.mainForm.disabled) {
      return this.openGenericConfirmDialog('Some changes are detected, if you leave you will lose them. ¿Do you want to continue?', null, false
      ).pipe(
        tap((result: boolean) => {
          if (result) {
            this.resetStatus();
          }
        })
      );
    }
    return of(true).pipe(
      tap(() => {
        this.resetStatus();
      })
  );
  }

  private openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

  private resetStatus(): void {
    this.imagesModificationService.setCurrentFormImage({ index: -1, image: undefined });
    this.imagesModificationService.setFormStatus(FormStatus.Read);
  }
}


Tengo estos tests:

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
      [MarketplaceImagesComponent,MockCustomizationSameDifferent],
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
    component.marketplaceId  = "CMS";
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

});

y necesito tests para cubrir los métodos openModal, initializeMarketplaceDetail y initImagesData