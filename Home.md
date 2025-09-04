import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { FormGroup } from '@angular/forms';
import { By } from '@angular/platform-browser';
import { of, throwError } from 'rxjs';
import { MarketPricingsService } from '../market-pricings.service';
import { ActivatedRoute } from '@angular/router';
import { MatRadioButton } from '@angular/material/radio';
import { PricingOrchestratorComponent } from '../../pricing-orchestrator/pricing-orchestrator.component';
import { PricingEditComponent } from '../../pricing-orchestrator/pricing-edit/pricing-edit.component';
import { PricingListComponent } from '../../pricing-orchestrator/pricing-list/pricing-list.component';
import { CustomizationSameDifferentComponent } from 'src/app/campaign-modification/controls/customization-same-different/customization-same-different.component';
import { SalePriceComponent } from '../../sale-price/sale-price.component';
import { PricingService } from '../../pricing-modification.service';
import { TabType } from 'src/app/campaign-modification/campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { PricingType } from 'src/app/enums/pricingType';
import { ComponentTestBase } from 'src/app/testing/componentTestBase';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MatDialog } from '@angular/material/dialog';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { CampaignMarketplaceDetail, LoanDetail, PricingDetail, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { FactoryData } from 'src/app/testing/factoryData';

describe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let mockPricingService: jasmine.SpyObj<PricingService>;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;
  let mockMarketPricingsService: any;
  let dialogSpy: any;
  beforeEach(async () => {

    mockMarketPricingsService = jasmine.createSpyObj('PricingService', [
      'getMarkeplacePricesDetailConfig', 'setLeaseAvailableChecked', 'setLoanAvailableChecked', 'setSaleAvailableChecked',
      'setLeaseGlobalInfoChecked', 'setLoanGlobalInfoChecked', 'setSaleGlobalInfoChecked',
      'setAllMarketplacePrices', 'setLeasePrices', 'setSalePrices', 'setLoanPrices', 'getCampaignMarketplaceModify'
    ]);
    mockMarketPricingsService.getMarkeplacePricesDetailConfig.and.returnValue(
      new CampaignMarketplaceDetailConfig({
        marketplaceId: '',
        status: '',
        publicationDate: undefined,
        cancelDate: undefined,
        errorDetail: '',
        externalId: undefined,
        pricings: [{} as PricingDetail],
        salePrices: [{} as SalePriceDetail],
        loanPrices: [{} as LoanDetail],
        images: [],
        availableFinanceModes: [],
        metadata: []
      } as CampaignMarketplaceDetail, true, true, true));
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(of({}));

    const activatedRouteStub = {
      paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
      parent: {
        parent: {
          parent: {
            data: of({
              resolvedData: {
                campaignDetail : FactoryData.createCampaignDetail(),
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

    mockPricingService = jasmine.createSpyObj('PricingService', [
      'updatePricings', 'deletePricings', 'setFormStatus', 'setCurrentPricing'
    ]);
    mockPricingService.updatePricings.and.returnValue(of({}));
    mockPricingService.deletePricings.and.returnValue(of({}));

    ComponentTestBase.configureTestingModule(
      [MarketplacePricingsComponent, PricingOrchestratorComponent, PricingEditComponent, PricingListComponent, CustomizationSameDifferentComponent,
        SalePriceComponent],
      [
        {
          provide: PricingService,
          useValue: mockPricingService
        },
        { provide: MarketPricingsService, useValue: mockMarketPricingsService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
      ]
    );
    dialogSpy = TestBed.inject(MatDialog);
    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;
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
    expect(component.campaignMarketplaceDetailConfig?.leaseAvailableChecked).toBeFalse();
  });

  it('should clear loanForm when loanAvailable is unchecked', () => {
    spyOn(component.loanForm, 'clear').and.callThrough();

    component.onLoanAvailableChange({ checked: false });

    expect(component.loanForm.clear).toHaveBeenCalled();
    expect(component.campaignMarketplaceDetailConfig?.loanAvailableChecked).toBeFalse();
  });

  it('should clear saleForm when saleAvailable is unchecked', () => {
    spyOn(component.saleForm, 'clear').and.callThrough();

    component.onSaleAvailableChange({ checked: false });

    expect(component.saleForm.clear).toHaveBeenCalled();
    expect(component.campaignMarketplaceDetailConfig?.saleAvailableChecked).toBeFalse();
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

    component.campaignMarketplaceDetailConfig!.pricings = [{ pricingId: 'old' } as PricingDetail];
    component.onShowLeaseGlobalInfoChange({ checked: true, source: {} });

    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should apply global sale info if confirmed in onShowSaleGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignSalePrices = [{ pricingId: 'globalSale' } as any];
    component.campaignMarketplaceDetailConfig!.salePrices = [{ pricingId: 'old' } as SalePriceDetail];
    component.onShowSaleGlobalInfoChange({ checked: true, source: {} });

    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should apply global loan info if confirmed in onShowLoanGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignLoanPrices = [{ pricingId: 'globalLoan' } as any];

    component.campaignMarketplaceDetailConfig!.loanPrices = [{ pricingId: 'old' } as LoanDetail];
    component.onShowLoanGlobalInfoChange({ checked: true, source: {} });

    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should uncheck all availability flags when onUseGlobal is true', () => {
    component.campaignMarketplaceDetailConfig!.leaseAvailableChecked = true;
    component.campaignMarketplaceDetailConfig!.loanAvailableChecked = true;
    component.campaignMarketplaceDetailConfig!.saleAvailableChecked = true;

    spyOn(component, 'onLeaseAvailableChange').and.callFake((value) => {
      component.c
