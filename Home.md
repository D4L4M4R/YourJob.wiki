Tengo este test:

import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';

import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalService } from "@azure/msal-angular";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { CampaignModificationService } from 'src/app/campaign-modification/campaign-modification.service';
import { ActivatedRoute } from '@angular/router';
import { ReactiveFormsModule, FormArray, FormGroup } from '@angular/forms';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';

fdescribe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let mockCampaignModificationService;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;

  beforeEach(async () => {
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

    await TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent, ActivatedRoute],
      imports: [MatDialogModule, ReactiveFormsModule],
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

    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;

    component.ngOnInit();
    fixture.detectChanges();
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

    // With samePricesAsGlobals=false, div with *ngIf="!samePricesAsGlobals" must render.
    // It shows Lease Prices panel.
    const leasePanel: HTMLElement = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();
    expect(leasePanel.textContent).toContain('Lease Prices');
  });
});

Que me da este error:
NullInjectorError: R3InjectorError(DynamicTestModule)[AuthService -> MsalService -> MsalService]: 
  NullInjectorError: No provider for MsalService!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'AuthService', 'MsalService', 'MsalService' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at injectInjectorOnly (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1107:40)
    at ɵɵinject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1113:60)
    at Object.factory (ng:///AuthService/ɵfac.js:4:55)
    at callback (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3237:47)
    at runInInjectorProfilerContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:872:9)
    at R3Injector.hydrate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3236:21)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3099:33)


Sin embargo este test no devuelve ese error:

import { ComponentFixture, TestBed, fakeAsync, tick } from "@angular/core/testing";
import { Component, Input } from "@angular/core";
import { FormGroup, FormsModule, ReactiveFormsModule } from "@angular/forms";
import { MatDialogModule } from "@angular/material/dialog";
import { RouterTestingModule } from "@angular/router/testing";
import { provideHttpClientTesting } from "@angular/common/http/testing";
import { of } from "rxjs";
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalService } from "@azure/msal-angular";
import { By } from "@angular/platform-browser";
import { DatePipe } from "@angular/common";
import { MatPaginatorModule } from "@angular/material/paginator";
import { MatNativeDateModule } from "@angular/material/core";
import { MatDatepickerModule } from "@angular/material/datepicker";
import { MatFormFieldModule } from "@angular/material/form-field";
import { MatIconModule } from "@angular/material/icon";
import { MatTableModule } from "@angular/material/table";
import { BrowserAnimationsModule } from "@angular/platform-browser/animations";
import { MatTabsModule } from "@angular/material/tabs";
import { OrderSummaryComponent } from "./orderSummary.component";
import { OrderService } from "../orders.service";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { OrderSummary } from "../orderSummary";
import { OrderStatus } from "src/app/enums/enumOrderStatus";
import { OrdersCriteria } from "../order";
import { NavigatorService } from "src/app/core/navigator.service";
import { MatCheckboxModule } from "@angular/material/checkbox";
import { NgChartsModule } from "ng2-charts";
import { OrderListComponent } from "../orderList/orderList.component";
import { provideHttpClient, withInterceptorsFromDi } from "@angular/common/http";

describe('OrderSummaryComponent', () => {
  let ordersSummaryMocked:OrderSummary[] = [
    {
      orderStatus:'created',
      countrySource:'ES',
      ordersCount:2,
      position:1,
      selected:false
    },
    {
      orderStatus:'validated',
      countrySource:'ES',
      ordersCount:3,
      position:2,
      selected:false
    }
  ];
  let component: OrderSummaryComponent;
  let fixture: ComponentFixture<OrderSummaryComponent>;
  let mockedTypedService:OrderService;
  let mockService;

  @Component({
    selector: 'pm-owners',
    template: '<p>MockOwnerComponent</p>'
  })
  class MockOwnerComponent { 
    @Input() showCountries: boolean = true;
    @Input() showMarketplaces: boolean = true;
    @Input() showBrands: boolean = false;
    @Input() useMarketplaceId: boolean = false;
    @Input() ownerRequired: boolean = false;
    @Input() countryRequired: boolean = false;
    @Input() form: FormGroup | undefined;
    @Input() submitted: boolean = false;
    @Input() firstLabel: string = 'ALL';
  }

  @Component({
    selector: 'wb-loading-spinner',
    template: '<p>LoadingSpinnerComponent</p>'
  })
  class MockLoadingSpinnerComponent {}

  @Component({
    selector: 'order-list',
    template: '<p>Order list</p>'
  })
  class MockOrderList {
    @Input() isSummary: boolean = true;
    @Input() formDirty: boolean = true;
  }

  beforeEach(async () => {

    mockService = jasmine.createSpyObj(['summaryCriteriaChanged']);
    mockService.ordersSummary$ = of(ordersSummaryMocked);            

    await TestBed.configureTestingModule({
    declarations: [OrderSummaryComponent, MockOwnerComponent, MockLoadingSpinnerComponent, MockOrderList],
    imports: [BrowserAnimationsModule, MatDialogModule, MatTableModule, NgChartsModule,
        MatPaginatorModule, MatDatepickerModule, MatFormFieldModule, MatNativeDateModule, MatIconModule, MatTabsModule, MatCheckboxModule,
        FormsModule, ReactiveFormsModule, RouterTestingModule],
    providers: [
        {
            provide: OrderService, useValue: mockService
        },
        MsalService,
        DatePipe,
        NavigatorService,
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
        provideHttpClientTesting()
    ]
})
    .compileComponents();

    fixture = TestBed.createComponent(OrderSummaryComponent);
    mockedTypedService = TestBed.inject(OrderService);
    component = fixture.componentInstance;    
    fixture.detectChanges();   
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
  it('should draw the order summary states once the service is called', fakeAsync(() => {
    let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == false);
    let onlyStatusNames = status.map(x => (x.Description ));
    let criteria = new OrdersCriteria('ES', 'ES', '', '',
      '','','','','','','','','','','',1, 10, '', '',
      '', '', onlyStatusNames);
    mockedTypedService!.summaryCriteriaChanged(criteria);
    
    expect(component.ordersSummary?.length).toBe(ordersSummaryMocked.length);

    let table = fixture.debugElement.query(By.css('.summaryTable > .mat-tab-link-container > .mat-tab-list > .mat-tab-links'));
    let title = fixture.debugElement.query(By.css('.title'));
    if(title)
    {
      const titleHtml = title.nativeElement.firstChild;
      expect(titleHtml.innerText).toBe('Orders Summary');
    }   
    else
      expect(title).toBeDefined();
    if(table)
    {
      const tableContainerHtml = table.nativeElement;
      expect(tableContainerHtml.children.length).toBe(ordersSummaryMocked.length);
    }
    else
      expect(table).toBeDefined();
  }));
});

Por qué? qué me falta?