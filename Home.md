Tengo los tests así:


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

fdescribe('MarketplacePricingsComponent', () => {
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

  it('should return false in checkValidData if no pricing options are selected when samePricesAsGlobals is false', () => {
    component.samePricesAsGlobals = false;
    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = false;
    }

    spyOn<any>(component, 'openDialog');

    const result = component.checkValidData();

    expect(result).toBeFalse();
    expect(component['openDialog']).toHaveBeenCalledWith("If you check the 'Different prices for this marketplace' option you need to select at least one option of price available.");
  });


  it('should return false in checkValidData if leasePricingNeeded is true', () => {
    component.samePricesAsGlobals = false;
    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = true;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.SetLeasePrices([]);
    }   

    spyOn<any>(component, 'openDialog');

    const result = component.checkValidData();

    expect(result).toBeFalse();
    expect(component['openDialog']).toHaveBeenCalledWith('If you select the available Lease option, you need to fill at least one price.');
  });


  it('should return false in checkValidData if salePricingNeeded or sale form invalid', () => {
    component.samePricesAsGlobals = false;

    const invalidFormGroup = new FormGroup({});
    spyOn(component.mainForm, 'get').and.returnValue(invalidFormGroup);
    spyOnProperty(invalidFormGroup, 'valid', 'get').and.returnValue(false);

    component.samePricesAsGlobals = false;

    console.log(component.campaignMarketplaceDetailConfig);
    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = true;
      (component.campaignMarketplaceDetailConfig as any)._salePrices = [];
      component.samePricesAsGlobals = false;
    }  

    spyOn<any>(component, 'openDialog');

    const result = component.checkValidData();

    expect(result).toBeFalse();
    expect(component['openDialog']).toHaveBeenCalledWith('Sale data is not valid.');
  });


  it('should return true in checkValidData when valid configuration is provided', () => {
    component.samePricesAsGlobals = false;

    const validFormGroup = new FormGroup({});
    spyOn(component.mainForm, 'get').and.returnValue(validFormGroup);
    spyOnProperty(validFormGroup, 'valid', 'get').and.returnValue(true);

    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = true;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = true;
      component.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = true;
    }      

    const result = component.checkValidData();

    expect(result).toBeTrue();
  });

  it('should return early in onSubmit if marketplaceId is not defined', () => {
    component.marketplaceId = undefined;

    spyOn<any>(component, 'checkValidData');

    component.onSubmit();

    expect(component['checkValidData']).not.toHaveBeenCalled();
  });

  it('should return early from onSubmit if checkValidData returns false', () => {
    component.marketplaceId = '123';
    component.samePricesAsGlobals = true;

    spyOn(component, 'checkValidData').and.returnValue(false);

    component.onSubmit();

    expect(mockPricingService.deletePricings).not.toHaveBeenCalled();
  });

  it('should open modal with lease pricing data when pricingType is lease', () => {
    const fakeLeasePricings = [{ pricingId: 'lease1' }] as any;
    component.campaignLeasePricings = fakeLeasePricings;

    // Simula un clic (posición del botón)
    const mockEvent = {
      target: {
        getBoundingClientRect: () => ({ left: 100 })
      }
    } as unknown as MouseEvent;

    const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

    component.openModal(mockEvent, PricingType.lease);

    expect(popupSpy).toHaveBeenCalledWith(
      'Global lease pricings',
      PricingType.lease,
      fakeLeasePricings,
      150,
      100
    );
  });


  it('should open modal with loan pricing data when pricingType is loan', () => {
    const fakeLoanPricings = [{ pricingId: 'loan1' }] as any;
    component.campaignLoanPrices = fakeLoanPricings;

    const mockEvent = {
      target: {
        getBoundingClientRect: () => ({ left: 200 })
      }
    } as unknown as MouseEvent;

    const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

    component.openModal(mockEvent, PricingType.loan);

    expect(popupSpy).toHaveBeenCalledWith(
      'Global loan pricings',
      PricingType.loan,
      fakeLoanPricings,
      150,
      200
    );
  });

  it('should open modal with sale pricing data when pricingType is sale', () => {
    const fakeSalePricings = [{ pricingId: 'sale1' }] as any;
    component.campaignSalePrices = fakeSalePricings;

    const mockEvent = {
      target: {
        getBoundingClientRect: () => ({ left: 300 })
      }
    } as unknown as MouseEvent;

    const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

    component.openModal(mockEvent, PricingType.sale);

    expect(popupSpy).toHaveBeenCalledWith(
      'Global sale pricings',
      PricingType.sale,
      fakeSalePricings,
      150,
      300
    );
  });

  it('should return early if marketplaceId is not set', () => {
    component.marketplaceId = undefined;
    component.onSubmit();

    expect(mockPricingService.deletePricings).not.toHaveBeenCalled();
    expect(mockPricingService.updatePricings).not.toHaveBeenCalled();
  });

  it('should return early if checkValidData returns false', () => {
    spyOn(component, 'checkValidData').and.returnValue(false);
    component.onSubmit();

    expect(mockPricingService.deletePricings).not.toHaveBeenCalled();
    expect(mockPricingService.updatePricings).not.toHaveBeenCalled();
  });
  

  it('should call updatePricings and persist on success when samePricesAsGlobals is false and modify data exists', fakeAsync(() => {
    component.samePricesAsGlobals = false;
    var spy = spyOn(component, 'checkValidData').and.returnValue(true);
    const mockModify = {
      pricings: [],
      salePrices: [],
      loanPrices: [],
      availableFinanceModes: []
    };
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(mockModify);
    spyOn(component as any, 'persistCampaignResolvedPricings');
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    mockPricingService.updatePricings.and.returnValue(of({}));

    component.onSubmit();
    tick();

    expect(mockMarketPricingsService.getCampaignMarketplaceModify).toHaveBeenCalledWith('123');
    expect(mockPricingService.updatePricings).toHaveBeenCalled();
    expect(component['persistCampaignResolvedPricings']).toHaveBeenCalledWith(mockModify.pricings, mockModify.salePrices, mockModify.loanPrices, mockModify.availableFinanceModes);
  })); 

  it('should open dialog on deletePricings error', fakeAsync(() => {
    component.samePricesAsGlobals = true;
    const error = new EntityTrackerError();
    error.message = 'Error deleting';
    mockPricingService.deletePricings.and.returnValue(throwError(() => error));

    component.onSubmit();
    tick();

    expect(dialogSpy.open).toHaveBeenCalled();
  }));

  it('should open dialog on updatePricings error', fakeAsync(() => {
    component.samePricesAsGlobals = false;
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue({});
    const error = new EntityTrackerError();
    error.message = 'Error updating';
    mockPricingService.updatePricings.and.returnValue(throwError(() => error));

    component.onSubmit();
    tick();

    expect(dialogSpy.open).toHaveBeenCalled();
  }));

    it('should push a new marketplace when list has items but no matching id (persistCampaignResolvedPricings)', () => {
    component.marketplaceId = 'target';
    component.campaignDetailResolved = {
      campaignDetail: {
        campaignMarketplaces: [{ marketplaceId: 'other' } as any], // length > 0, pero sin match
      }
    } as any;

    const lease = [{ pricingId: 'p1' }] as any;
    const loan  = [{ pricingId: 'l1' }] as any;
    const sale  = [{ pricingId: 's1' }] as any;
    const modes = ['Lease', 'Loan'];

    (component as any).persistCampaignResolvedPricings(lease, sale, loan, modes);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces!;
    expect(cms.length).toBe(2);
    const newEntry = cms[1];
    expect(newEntry.pricings).toEqual(lease);
    expect(newEntry.salePrices).toEqual(sale);
    expect(newEntry.loanPrices).toEqual(loan);
    // En esta rama no se establece marketplaceId explícitamente; no lo comprobamos.
  });

  // -------- onShowLeaseGlobalInfoChange: ELSE branches --------

  it('onShowLeaseGlobalInfoChange should init with GLOBAL when checked=true and there are NO local lease prices', () => {
    const spyInit = spyOn<any>(component, 'initLeaseData');
    component.campaignLeasePricings = [{ pricingId: 'globalLease' } as any];
    component.campaignMarketplaceDetailConfig!.pricings = undefined; // dispara el else interno
    component.onShowLeaseGlobalInfoChange({ checked: true, source: {} });

    expect(spyInit).toHaveBeenCalledWith(component.campaignLeasePricings, true);
  });

  it('onShowLeaseGlobalInfoChange should clear when checked=false', () => {
    const spyInit = spyOn<any>(component, 'initLeaseData');
    component.onShowLeaseGlobalInfoChange({ checked: false, source: {} });

    expect(spyInit).toHaveBeenCalledWith(undefined, true);
  });

  it('onShowLeaseGlobalInfoChange should uncheck and NOT init when user cancels confirm', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
    const spyInit = spyOn<any>(component, 'initLeaseData');

    component.campaignMarketplaceDetailConfig!.pricings = [{ pricingId: 'local' } as any];

    const evt = { checked: true, source: { checked: true } };
    component.onShowLeaseGlobalInfoChange(evt as any);

    expect(evt.source.checked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked).toBeFalse();
    expect(spyInit).not.toHaveBeenCalled();
  });

  // -------- onShowSaleGlobalInfoChange: ELSE branches --------

  it('onShowSaleGlobalInfoChange should init with GLOBAL when checked=true and there are NO local sale prices', () => {
    const spyInit = spyOn<any>(component, 'initSaleData');
    component.campaignSalePrices = [{ pricingId: 'globalSale' } as any];
    component.campaignMarketplaceDetailConfig!.salePrices = undefined;

    component.onShowSaleGlobalInfoChange({ checked: true, source: {} });

    expect(spyInit).toHaveBeenCalledWith(component.campaignSalePrices, true);
  });

  it('onShowSaleGlobalInfoChange should clear when checked=false', () => {
    const spyInit = spyOn<any>(component, 'initSaleData');
    component.onShowSaleGlobalInfoChange({ checked: false, source: {} });

    expect(spyInit).toHaveBeenCalledWith(undefined, true);
  });

  it('onShowSaleGlobalInfoChange should uncheck and NOT init when user cancels confirm', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
    const spyInit = spyOn<any>(component, 'initSaleData');

    component.campaignMarketplaceDetailConfig!.salePrices = [{ pricingId: 'localSale' } as any];

    const evt = { checked: true, source: { checked: true } };
    component.onShowSaleGlobalInfoChange(evt as any);

    expect(evt.source.checked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked).toBeFalse();
    expect(spyInit).not.toHaveBeenCalled();
  });

  // -------- onShowLoanGlobalInfoChange: ELSE branches --------

  it('onShowLoanGlobalInfoChange should init with GLOBAL when checked=true and there are NO local loan prices', () => {
    const spyInit = spyOn<any>(component, 'initLoanData');
    component.campaignLoanPrices = [{ pricingId: 'globalLoan' } as any];
    component.campaignMarketplaceDetailConfig!.loanPrices = undefined;

    component.onShowLoanGlobalInfoChange({ checked: true, source: {} });

    expect(spyInit).toHaveBeenCalledWith(component.campaignLoanPrices, true);
  });

  it('onShowLoanGlobalInfoChange should clear when checked=false', () => {
    const spyInit = spyOn<any>(component, 'initLoanData');
    component.onShowLoanGlobalInfoChange({ checked: false, source: {} });

    expect(spyInit).toHaveBeenCalledWith(undefined, true);
  });

  it('onShowLoanGlobalInfoChange should uncheck and NOT init when user cancels confirm', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(false));
    const spyInit = spyOn<any>(component, 'initLoanData');

    component.campaignMarketplaceDetailConfig!.loanPrices = [{ pricingId: 'localLoan' } as any];

    const evt = { checked: true, source: { checked: true } };
    component.onShowLoanGlobalInfoChange(evt as any);

    expect(component.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked).toBeFalse();
    expect(spyInit).not.toHaveBeenCalled();
  });

});


y me dan estos errores:

[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onShowLoanGlobalInfoChange should uncheck and NOT init when user cancels confirm](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onShowLoanGlobalInfoChange%20should%20uncheck%20and%20NOT%20init%20when%20user%20cancels%20confirm)
Expected true to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:680:78)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onShowLeaseGlobalInfoChange should uncheck and NOT init when user cancels confirm](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onShowLeaseGlobalInfoChange%20should%20uncheck%20and%20NOT%20init%20when%20user%20cancels%20confirm)
Expected true to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:615:79)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [onShowSaleGlobalInfoChange should uncheck and NOT init when user cancels confirm](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20onShowSaleGlobalInfoChange%20should%20uncheck%20and%20NOT%20init%20when%20user%20cancels%20confirm)
Expected true to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:648:78)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)