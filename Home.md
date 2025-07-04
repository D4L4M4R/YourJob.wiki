Tengo esto:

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
  let component: MarketplacePricingsComponent;
  let mockCampaignModificationService: PricingService;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;
  let fakeCampaignMarketplaceDetailConfig: any;
  let marketPricingsService: jasmine.SpyObj<MarketPricingsService>;
  let pricingModificationService: jasmine.SpyObj<PricingService>;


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

    const mockMarketPricingsService = {
      getMarkeplacePricesDetailConfig: (id: string) => {
        return fakeCampaignMarketplaceDetailConfig;
      },
      setLeaseAvailableChecked: () => { },
      setLoanAvailableChecked: () => { },
      setSaleAvailableChecked: () => { },
      setLeaseGlobalInfoChecked: () => { },
      setLoanGlobalInfoChecked: () => { },
      setSaleGlobalInfoChecked: () => { },
      setAllMarketplacePrices: () => { },
      setLeasePrices: () => { },
      setSalePrices: () => { },
      setLoanPrices: () => { },
    };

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

    marketPricingsService = TestBed.inject(MarketPricingsService) as jasmine.SpyObj<MarketPricingsService>;
    pricingModificationService = TestBed.inject(PricingService) as jasmine.SpyObj<PricingService>;

    mockCampaignModificationService = jasmine.createSpyObj([
      'updatePricings', 'deletePricings'
    ]);

    await TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent, PricingOrchestratorComponent, PricingEditComponent, PricingListComponent, CustomizationSameDifferentComponent,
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
        {
          provide: CampaignModificationService,
          useValue: mockCampaignModificationService
        },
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
        { provide: MatDialog, useValue: { open: () => ({ afterClosed: () => of(true) }) } }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;

    component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;

    //component.ngOnInit();
    fixture.detectChanges();
  });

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
        pricings: undefined,
        salePrices: undefined,
        loanPrices: undefined,
        images: undefined,
        availableFinanceModes: ['lease'],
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
      marketPricingsService.getCampaignMarketplaceModify.and.returnValue({
        pricings: undefined,
        salePrices: undefined,
        loanPrices: undefined,
        images: undefined,
        availableFinanceModes: undefined
      });
      pricingModificationService.updatePricings.and.returnValue(of({}));
      spyOn<any>(component, 'handleApiResponse').and.returnValue(true);
      const persistSpy = spyOn<any>(component, 'persistCampaignResolvedPricings');

      // Simulate undefined returned in the second call
      marketPricingsService.getCampaignMarketplaceModify
        .withArgs('mp1')
        .and.returnValues({
          pricings: undefined,
          salePrices: undefined,
          loanPrices: undefined,
          images: undefined,
          availableFinanceModes: undefined
        }, undefined);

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
      marketPricingsService.getCampaignMarketplaceModify.and.returnValue({
        pricings: undefined,
        salePrices: undefined,
        loanPrices: undefined,
        images: undefined,
        availableFinanceModes: undefined
      });
      pricingModificationService.updatePricings.and.returnValue({
        subscribe: ({ error }: any) => error(error)
      } as any);

      component.onSubmit();

      expect(dialogSpy).toHaveBeenCalledWith('Update error');
    });
  });

});


Y lo que antes funcionaba ahora ha dejado de funcionar. Me da todos estos errores:

[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should create campaignMarketplaces array if undefined in persistCampaignResolvedPricings](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20create%20campaignMarketplaces%20array%20if%20undefined%20in%20persistCampaignResolvedPricings)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should uncheck all availability flags when onUseGlobal is true](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20uncheck%20all%20availability%20flags%20when%20onUseGlobal%20is%20true)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should update existing marketplace in persistCampaignResolvedPricings](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20update%20existing%20marketplace%20in%20persistCampaignResolvedPricings)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should open confirm dialog on canDeactivate if form is dirty](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20open%20confirm%20dialog%20on%20canDeactivate%20if%20form%20is%20dirty)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should add new marketplace in persistCampaignResolvedPricings if not found](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20add%20new%20marketplace%20in%20persistCampaignResolvedPricings%20if%20not%20found)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should return if checkValidData() returns false](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20return%20if%20checkValidData()%20returns%20false)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should do nothing if marketplaceId is undefined](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20do%20nothing%20if%20marketplaceId%20is%20undefined)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should call openDialog with error message if deletePricings fails](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20call%20openDialog%20with%20error%20message%20if%20deletePricings%20fails)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should persist empty data if getCampaignMarketplaceModify returns undefined after update](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20persist%20empty%20data%20if%20getCampaignMarketplaceModify%20returns%20undefined%20after%20update)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should call updatePricings if samePricesAsGlobals is false and data is valid](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20call%20updatePricings%20if%20samePricesAsGlobals%20is%20false%20and%20data%20is%20valid)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should call deletePricings if samePricesAsGlobals is true](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20call%20deletePricings%20if%20samePricesAsGlobals%20is%20true)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onSubmit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit) > [should call openDialog with error message if updatePricings fails](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onSubmit%20should%20call%20openDialog%20with%20error%20message%20if%20updatePricings%20fails)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should create](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20create)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should mantain the options (div with class "containerColumns") when click on radio button "globals" and cancel the confirm dialog](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20mantain%20the%20options%20(div%20with%20class%20%22containerColumns%22)%20when%20click%20on%20radio%20button%20%22globals%22%20and%20cancel%20the%20confirm%20dialog)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should initialize form on ngOnInit](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20initialize%20form%20on%20ngOnInit)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should show the options (div with class "containerColumns") when click on radio button "customized"](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20show%20the%20options%20(div%20with%20class%20%22containerColumns%22)%20when%20click%20on%20radio%20button%20%22customized%22)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should clear loanForm when loanAvailable is unchecked](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20clear%20loanForm%20when%20loanAvailable%20is%20unchecked)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should apply global loan info if confirmed in onShowLoanGlobalInfoChange](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20apply%20global%20loan%20info%20if%20confirmed%20in%20onShowLoanGlobalInfoChange)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should clear saleForm when saleAvailable is unchecked](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20clear%20saleForm%20when%20saleAvailable%20is%20unchecked)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should apply global sale info if confirmed in onShowSaleGlobalInfoChange](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20apply%20global%20sale%20info%20if%20confirmed%20in%20onShowSaleGlobalInfoChange)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should apply global lease info if confirmed in onShowLeaseGlobalInfoChange](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20apply%20global%20lease%20info%20if%20confirmed%20in%20onShowLeaseGlobalInfoChange)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should clear leaseForm when leaseAvailable is unchecked](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20clear%20leaseForm%20when%20leaseAvailable%20is%20unchecked)
NullInjectorError: R3InjectorError(DynamicTestModule)[PricingService -> HttpClient -> HttpClient]: 
  NullInjectorError: No provider for HttpClient!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'PricingService', 'HttpClient', 'HttpClient' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///PricingService/ɵfac.js:4:58)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)