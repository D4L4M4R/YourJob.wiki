Ahora tengo esto:

import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';

import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalService } from "@azure/msal-angular";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { CampaignModificationService } from 'src/app/campaign-modification/campaign-modification.service';
import { ReactiveFormsModule } from '@angular/forms';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { RouterTestingModule } from '@angular/router/testing';
import { MarketPricingsService } from '../market-pricings.service';
import { ActivatedRoute } from '@angular/router';
import { MatRadioButton, MatRadioModule } from '@angular/material/radio';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { MatCard, MatCardContent } from '@angular/material/card';
import { MatSlideToggle } from '@angular/material/slide-toggle';
import { PricingOrchestratorComponent } from '../../pricing-orchestrator/pricing-orchestrator.component';
import { PricingEditComponent } from '../../pricing-orchestrator/pricing-edit/pricing-edit.component';
import { MatAccordion, MatExpansionPanel, MatExpansionPanelHeader, MatExpansionPanelTitle } from '@angular/material/expansion';
import { PricingListComponent } from '../../pricing-orchestrator/pricing-list/pricing-list.component';
import { CustomizationSameDifferentComponent } from 'src/app/campaign-modification/controls/customization-same-different/customization-same-different.component';
import { MatCheckbox } from '@angular/material/checkbox';
import { MatIcon } from '@angular/material/icon';
import { SalePriceComponent } from '../../sale-price/sale-price.component';
import { PricingService } from '../../pricing-modification.service';
import { TabType } from 'src/app/campaign-modification/campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';

fdescribe('MarketplacePricingsComponent', () => {
  // let component: MarketplacePricingsComponent;
  // let mockCampaignModificationService: PricingService;
  // let fixture: ComponentFixture<MarketplacePricingsComponent>;
  // let fakeCampaignMarketplaceDetailConfig: any;
  // let marketPricingsService: jasmine.SpyObj<MarketPricingsService>;
  // let pricingModificationService: jasmine.SpyObj<PricingService>;
  let component: MarketplacePricingsComponent;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;

  let mockCampaignModificationService: jasmine.SpyObj<PricingService>;
  let mockMarketPricingsService: jasmine.SpyObj<MarketPricingsService>;

  let fakeCampaignMarketplaceDetailConfig: any;

  beforeEach(async () => {
    fakeCampaignMarketplaceDetailConfig = {
      leaseAvailableChecked: false,
      loanAvailableChecked: false,
      saleAvailableChecked: false,
      leaseGlobalInfoChecked: false,
      saleGlobalInfoChecked: false,
      loanGlobalInfoChecked: false,
      thereIsLeaseGlobalInfo: true,
      thereIsSaleGlobalInfo: true,
      thereIsLoanGlobalInfo: true,
      SetSalePrices: jasmine.createSpy('SetSalePrices'),
      CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
      SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
      CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
      SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
      CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
    };

    mockMarketPricingsService = jasmine.createSpyObj<MarketPricingsService>('MarketPricingsService', [
      'getMarkeplacePricesDetailConfig',
      'getCampaignMarketplaceModify',
      'setLeaseAvailableChecked',
      'setLoanAvailableChecked',
      'setSaleAvailableChecked',
      'setLeaseGlobalInfoChecked',
      'setLoanGlobalInfoChecked',
      'setSaleGlobalInfoChecked',
      'setAllMarketplacePrices',
      'setLeasePrices',
      'setSalePrices',
      'setLoanPrices',
    ]);

    mockMarketPricingsService.getMarkeplacePricesDetailConfig.and.returnValue(fakeCampaignMarketplaceDetailConfig);
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue({
      pricings: undefined,
      salePrices: undefined,
      loanPrices: undefined,
      images: undefined,
      availableFinanceModes: undefined
    }); // default return, can be overridden in tests

    mockCampaignModificationService = jasmine.createSpyObj<PricingService>('PricingService', [
      'updatePricings',
      'deletePricings'
    ]);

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
                  campaignMarketplaces: []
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

    await TestBed.configureTestingModule({
      declarations: [
        MarketplacePricingsComponent,
        PricingOrchestratorComponent,
        PricingEditComponent,
        PricingListComponent,
        CustomizationSameDifferentComponent,
        SalePriceComponent
      ],
      imports: [
        MatDialogModule,
        MatRadioModule,
        ReactiveFormsModule,
        RouterTestingModule,
        BrowserAnimationsModule,
        MatCard,
        MatSlideToggle,
        MatExpansionPanel,
        MatCheckbox,
        MatCardContent,
        MatIcon,
        MatAccordion,
        MatExpansionPanelHeader,
        MatExpansionPanelTitle
      ],
      providers: [
        { provide: CampaignModificationService, useValue: mockCampaignModificationService },
        { provide: MarketPricingsService, useValue: mockMarketPricingsService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
        MsalService,
        {
          provide: MSAL_INSTANCE,
          useFactory: MSALInstanceFactory,
        },
        {
          provide: MSAL_GUARD_CONFIG,
          useFactory: MSALGuardConfigFactory,
        },
        {
          provide: MSAL_INTERCEPTOR_CONFIG,
          useFactory: MSALInterceptorConfigFactory,
        },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
        {
          provide: MatDialog,
          useValue: {
            open: () => ({
              afterClosed: () => of(true)
            })
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;

    component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;
    fixture.detectChanges();
  });


  // beforeEach(async () => {
  //   fakeCampaignMarketplaceDetailConfig = {
  //     leaseAvailableChecked: false,
  //     loanAvailableChecked: false,
  //     saleAvailableChecked: false,
  //     leaseGlobalInfoChecked: false,
  //     saleGlobalInfoChecked: false,
  //     loanGlobalInfoChecked: false,
  //     thereIsLeaseGlobalInfo: true,
  //     thereIsSaleGlobalInfo: true,
  //     thereIsLoanGlobalInfo: true,
  //     SetSalePrices: jasmine.createSpy('SetSalePrices'),
  //     CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
  //     SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
  //     CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
  //     SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
  //     CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
  //   };

  //   const mockMarketPricingsService = {
  //     getMarkeplacePricesDetailConfig: (id: string) => {
  //       return fakeCampaignMarketplaceDetailConfig;
  //     },
  //     setLeaseAvailableChecked: () => { },
  //     setLoanAvailableChecked: () => { },
  //     setSaleAvailableChecked: () => { },
  //     setLeaseGlobalInfoChecked: () => { },
  //     setLoanGlobalInfoChecked: () => { },
  //     setSaleGlobalInfoChecked: () => { },
  //     setAllMarketplacePrices: () => { },
  //     setLeasePrices: () => { },
  //     setSalePrices: () => { },
  //     setLoanPrices: () => { },
  //   };

  //   const activatedRouteStub = {
  //     paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
  //     parent: {
  //       parent: {
  //         parent: {
  //           data: of({
  //             resolvedData: {
  //               campaignDetail: {
  //                 id: 1,
  //                 vat: 21,
  //                 currency: 'EUR',
  //                 pricings: [],
  //                 loanPrices: [],
  //                 salePrices: [],
  //                 draft: false,
  //                 campaignMarketplaces: []
  //               },
  //               masterData: {
  //                 [TabType.Metadata]: [
  //                   {
  //                     field: FieldType[FieldType.mileage_unit_of_measure],
  //                     code: 'KM',
  //                     tenant: 'any',
  //                     value: 'Kilómetros',
  //                     id: '1'
  //                   }
  //                 ]
  //               }
  //             }
  //           })
  //         }
  //       }
  //     }
  //   };

  //   marketPricingsService = TestBed.inject(MarketPricingsService) as jasmine.SpyObj<MarketPricingsService>;
  //   pricingModificationService = TestBed.inject(PricingService) as jasmine.SpyObj<PricingService>;

  //   mockCampaignModificationService = jasmine.createSpyObj([
  //     'updatePricings', 'deletePricings'
  //   ]);

  //   await TestBed.configureTestingModule({
  //     declarations: [MarketplacePricingsComponent, PricingOrchestratorComponent, PricingEditComponent, PricingListComponent, CustomizationSameDifferentComponent,
  //       SalePriceComponent
  //     ],
  //     imports: [
  //       MatDialogModule,
  //       MatRadioModule,
  //       ReactiveFormsModule,
  //       RouterTestingModule,
  //       BrowserAnimationsModule,
  //       MatCard,
  //       MatSlideToggle,
  //       MatExpansionPanel,
  //       MatCheckbox,
  //       MatCardContent,
  //       MatIcon,
  //       MatAccordion,
  //       MatExpansionPanelHeader,
  //       MatExpansionPanelTitle
  //     ],
  //     providers: [
  //       {
  //         provide: CampaignModificationService,
  //         useValue: mockCampaignModificationService
  //       },
  //       { provide: MarketPricingsService, useValue: mockMarketPricingsService },
  //       { provide: ActivatedRoute, useValue: activatedRouteStub },
  //       MsalService,
  //       {
  //         provide: MSAL_INSTANCE,
  //         useFactory: MSALInstanceFactory,
  //       },
  //       {
  //         provide: MSAL_GUARD_CONFIG,
  //         useFactory: MSALGuardConfigFactory,
  //       },
  //       {
  //         provide: MSAL_INTERCEPTOR_CONFIG,
  //         useFactory: MSALInterceptorConfigFactory,
  //       },
  //       provideHttpClient(withInterceptorsFromDi()),
  //       provideHttpClientTesting(),
  //       { provide: MatDialog, useValue: { open: () => ({ afterClosed: () => of(true) }) } }
  //     ]
  //   }).compileComponents();

  //   fixture = TestBed.createComponent(MarketplacePricingsComponent);
  //   component = fixture.componentInstance;

  //   component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;

  //   //component.ngOnInit();
  //   fixture.detectChanges();
  // });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should show the options (div with class "containerColumns") when click on radio button "customized"', () => {
    expect(component.samePricesAsGlobals).toBeTrue();

    const radioButtons = fixture.debugElement.queryAll(By.directive(MatRadioButton));
    expect(radioButtons.length).toBeGreaterThan(0);

    let customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );

    expect(customizedRadio).toBeTruthy();

    customizedRadio?.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    fixture.detectChanges();

    const toggleOptions = fixture.debugElement.query(By.css(".containerColumns"));
    expect(toggleOptions).toBeTruthy();
  });

  it('should mantain the options (div with class "containerColumns") when click on radio button "globals" and cancel the confirm dialog', () => {
    component.samePricesAsGlobals = false;
    expect(component.samePricesAsGlobals).toBeFalse();

    const radioButtons = fixture.debugElement.queryAll(By.directive(MatRadioButton));
    expect(radioButtons.length).toBeGreaterThan(0);

    let globalRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'globals'
    );

    expect(globalRadio).toBeTruthy();

    globalRadio?.triggerEventHandler('change', { value: 'globals', source: { checked: false } });
    fixture.detectChanges();

    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));

    const toggleOptions = fixture.debugElement.query(By.css(".containerColumns"));
    expect(toggleOptions).toBeTruthy();
  });


  it('should initialize form on ngOnInit', () => {
    component.ngOnInit();
    expect(component.mainForm).toBeDefined();
    expect(component.mainForm.get('lease')).toBeTruthy();
    expect(component.mainForm.get('loan')).toBeTruthy();
    expect(component.mainForm.get('sale')).toBeTruthy();
  });

  it('should clear leaseForm when leaseAvailable is unchecked', () => {
    spyOn(component.leaseForm, 'clear').and.callThrough();

    component.onLeaseAvailableChange({ checked: false });

    expect(component.leaseForm.clear).toHaveBeenCalled();
    expect(fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
  });

  it('should clear loanForm when loanAvailable is unchecked', () => {
    spyOn(component.loanForm, 'clear').and.callThrough();

    component.onLoanAvailableChange({ checked: false });

    expect(component.loanForm.clear).toHaveBeenCalled();
    expect(fakeCampaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
  });

  it('should clear saleForm when saleAvailable is unchecked', () => {
    spyOn(component.saleForm, 'clear').and.callThrough();

    component.onSaleAvailableChange({ checked: false });

    expect(component.saleForm.clear).toHaveBeenCalled();
    expect(fakeCampaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();
  });

  it('should open confirm dialog on canDeactivate if form is dirty', fakeAsync(() => {
    component.mainForm.markAsDirty();
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));

    let result = false;
    component.canDeactivate().subscribe(r => result = r);
    tick();

    expect(component['openGenericConfirmDialog']).toHaveBeenCalled();
    expect(result).toBeTrue();
  }));

  it('should update existing marketplace in persistCampaignResolvedPricings', () => {
    component.marketplaceId = '123';
    component.campaignDetailResolved = {
      campaignDetail: {
        campaignMarketplaces: [{ marketplaceId: '123' }],
      }
    } as any;

    const lease = [{ pricingId: 'p1' }] as any;
    const loan = [{ pricingId: 'l1' }] as any;
    const sale = [{ pricingId: 's1' }] as any;
    const financeModes = ['Lease', 'Loan'];

    (component as any).persistCampaignResolvedPricings(lease, sale, loan, financeModes);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces;

    expect(cms).not.toBeUndefined();
    expect(cms?.length).toBeGreaterThan(0);

    const cm = cms![0];

    expect(cm.loanPrices).toEqual(loan);
    expect(cm.salePrices).toEqual(sale);
    expect(cm.pricings).toEqual(lease);
    expect(cm.availableFinanceModes).toEqual(financeModes);
  });

  it('should add new marketplace in persistCampaignResolvedPricings if not found', () => {
    component.marketplaceId = '999';
    component.campaignDetailResolved = {
      campaignDetail: {
        campaignMarketplaces: []
      }
    } as any;

    const lease = [{ pricingId: 'p1' }] as any;

    (component as any).persistCampaignResolvedPricings(lease, undefined, undefined, undefined);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces;

    expect(cms).not.toBeUndefined();
    expect(cms?.length).toBeGreaterThan(0);

    const cm = cms![0];

    expect(cm.marketplaceId).toBe('999');
    expect(cm.pricings).toEqual(lease);
  });

  it('should create campaignMarketplaces array if undefined in persistCampaignResolvedPricings', () => {
    component.marketplaceId = 'xyz';
    component.campaignDetailResolved = {
      campaignDetail: {}
    } as any;

    const sale = [{ pricingId: 's1' }] as any;

    (component as any).persistCampaignResolvedPricings(undefined, sale, undefined, undefined);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces;

    expect(cms).not.toBeUndefined();
    expect(cms?.length).toBeGreaterThan(0);

    const cm = cms![0];

    expect(cm.marketplaceId).toBe('xyz');
    expect(cm.salePrices).toEqual(sale);
  });

  it('should apply global lease info if confirmed in onShowLeaseGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignLeasePricings = [{ pricingId: 'globalLease' } as any];

    fakeCampaignMarketplaceDetailConfig.pricings = [{ pricingId: 'old' }];
    component.onShowLeaseGlobalInfoChange({ checked: true, source: {} });

    expect(fakeCampaignMarketplaceDetailConfig.SetLeasePrices).toHaveBeenCalled();
    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should apply global sale info if confirmed in onShowSaleGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignSalePrices = [{ pricingId: 'globalSale' } as any];

    fakeCampaignMarketplaceDetailConfig.salePrices = [{ pricingId: 'old' }];
    component.onShowSaleGlobalInfoChange({ checked: true, source: {} });

    expect(fakeCampaignMarketplaceDetailConfig.SetSalePrices).toHaveBeenCalled();
    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should apply global loan info if confirmed in onShowLoanGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignLoanPrices = [{ pricingId: 'globalLoan' } as any];

    fakeCampaignMarketplaceDetailConfig.loanPrices = [{ pricingId: 'old' }];
    component.onShowLoanGlobalInfoChange({ checked: true, source: {} });

    expect(fakeCampaignMarketplaceDetailConfig.SetLoanPrices).toHaveBeenCalled();
    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should uncheck all availability flags when onUseGlobal is true', () => {
    fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked = true;
    fakeCampaignMarketplaceDetailConfig.loanAvailableChecked = true;
    fakeCampaignMarketplaceDetailConfig.saleAvailableChecked = true;

    component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;

    spyOn(component, 'onLeaseAvailableChange').and.callFake((value) => {
      component.campaignMarketplaceDetailConfig!.leaseAvailableChecked = value;
    });
    spyOn(component, 'onLoanAvailableChange').and.callFake((value) => {
      component.campaignMarketplaceDetailConfig!.loanAvailableChecked = value;
    });
    spyOn(component, 'onSaleAvailableChange').and.callFake((value) => {
      component.campaignMarketplaceDetailConfig!.saleAvailableChecked = value;
    });

    component.onUseGlobal(true);

    expect(component.campaignMarketplaceDetailConfig!.leaseAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.loanAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.saleAvailableChecked).toBeFalse();

    expect(component.onLeaseAvailableChange).toHaveBeenCalledWith(false);
    expect(component.onLoanAvailableChange).toHaveBeenCalledWith(false);
    expect(component.onSaleAvailableChange).toHaveBeenCalledWith(false);
  });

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
        pricings: [],
        loanPrices: [],
        salePrices: [],
        availableFinanceModes: ['Cash'],
        images: undefined
      };

      spyOn(mockMarketPricingsService, 'getCampaignMarketplaceModify').and.returnValue(mockPricingData);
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
      spyOn(mockMarketPricingsService, 'getCampaignMarketplaceModify').and.returnValue(undefined);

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

      spyOn(mockMarketPricingsService, 'getCampaignMarketplaceModify').and.returnValue({
        pricings: undefined,
        salePrices: undefined,
        loanPrices: undefined,
        images: undefined,
        availableFinanceModes: undefined
      });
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


});


Y me da estos errores:

[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should open error dialog if updatePricings fails](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20open%20error%20dialog%20if%20updatePricings%20fails)
Error: <spyOn> : getCampaignMarketplaceModify has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:657:7)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should do nothing if marketplaceId is undefined](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20do%20nothing%20if%20marketplaceId%20is%20undefined)
Error: <spyOn> : updatePricings has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:563:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should return if checkValidData() returns false](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20return%20if%20checkValidData()%20returns%20false)
Error: <spyOn> : updatePricings has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:570:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should call deletePricings and clear marketplace prices if samePricesAsGlobals is true](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20call%20deletePricings%20and%20clear%20marketplace%20prices%20if%20samePricesAsGlobals%20is%20true)
Error: <spyOn> : deletePricings has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:583:7)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should call updatePricings and persist data if samePricesAsGlobals is false](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20call%20updatePricings%20and%20persist%20data%20if%20samePricesAsGlobals%20is%20false)
Error: <spyOn> : getCampaignMarketplaceModify has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:606:7)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should fallback to empty data if getCampaignMarketplaceModify returns undefined](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20fallback%20to%20empty%20data%20if%20getCampaignMarketplaceModify%20returns%20undefined)
Error: <spyOn> : updatePricings has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:623:7)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should open error dialog if deletePricings fails](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20open%20error%20dialog%20if%20deletePricings%20fails)
Error: <spyOn> : deletePricings has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:641:7)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)