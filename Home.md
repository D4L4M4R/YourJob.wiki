Tengo este error:

Error: Cannot configure the test module when the test module has already been instantiated. Make sure you are not using `inject` before `TestBed.configureTestingModule`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1944:14)
    at TestBedImpl.configureTestingModule (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1789:37)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:77:13)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)


Y este es el fichero con los tests:

import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';

import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CampaignModificationService } from 'src/app/campaign-modification/campaign-modification.service';
import { ActivatedRoute } from '@angular/router';
import { ReactiveFormsModule, FormArray, FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';

fdescribe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let mockCampaignModificationService;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent],
      imports: [ReactiveFormsModule],
      providers: [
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
          provide: ActivatedRoute,
          useValue: {}
        },
        { provide: MatDialog, useValue: { open: () => ({ afterClosed: () => of(true) }) } }
      ]
    }).compileComponents();
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;

    // component.campaignMarketplaceDetailConfig = {};
    //  {
    //   leaseAvailableChecked: true,
    //   loanAvailableChecked: true,
    //   saleAvailableChecked: true,
    //   leaseGlobalInfoChecked: false,
    //   saleGlobalInfoChecked: false,
    //   loanGlobalInfoChecked: false,
    //   thereIsLeaseGlobalInfo: true,
    //   thereIsSaleGlobalInfo: true,
    //   thereIsLoanGlobalInfo: true,
    //   // Métodos dummy (puedes usar spies para verificar si se llamaron)
    //   SetSalePrices: jasmine.createSpy('SetSalePrices'),
    //   CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
    //   SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
    //   CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
    //   SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
    //   CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
    // };

    mockCampaignModificationService = jasmine.createSpyObj([
      'updatePricings', 'deletePricings'
    ]);

    TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent, ActivatedRoute],
      providers: [
        { provide: CampaignModificationService, useValue: mockCampaignModificationService },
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
        }
      ]
    });
    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();

    component.ngOnInit();
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should show the options (div with class "containerColumns") when click on radio button "customized"', () => {
    expect(component.samePricesAsGlobals).toBeTrue();
    expect(fixture.nativeElement.innerHTML).not.toContain('Lease Prices');

    const radioButtons = fixture.debugElement.queryAll(By.css('mat-radio-button'));
    const customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );
    expect(customizedRadio).toBeTruthy();

    customizedRadio?.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    fixture.detectChanges();

    expect(component.samePricesAsGlobals).toBeFalse();

    // Con samePricesAsGlobals false, el div con *ngIf="!samePricesAsGlobals" se debe renderizar.
    // Por ejemplo, se muestra el panel de Lease Prices.
    const leasePanel: HTMLElement = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();
    expect(leasePanel.textContent).toContain('Lease Prices');
  });
});
