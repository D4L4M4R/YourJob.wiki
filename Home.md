import { ComponentFixture, TestBed, fakeAsync } from "@angular/core/testing";
import { Component, Input } from "@angular/core";
import { FormGroup, FormsModule, ReactiveFormsModule } from "@angular/forms";
import { MatDialogModule } from "@angular/material/dialog";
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
import { OrderSummaryComponent } from "./orderSummary.component";
import { OrderService } from "../orders.service";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { OrderSummary } from "../orderSummary";
import { OrderStatus } from "src/app/enums/enumOrderStatus";
import { OrdersCriteria } from "../order";
import { NavigatorService } from "src/app/core/navigator.service";
import { MatCheckboxChange, MatCheckboxModule } from "@angular/material/checkbox";
import { NgChartsModule } from "ng2-charts";
import { provideHttpClient, withInterceptorsFromDi } from "@angular/common/http";
import { ActivatedRoute, RouterModule } from "@angular/router";

fdescribe('OrderSummaryComponent', () => {
  let ordersSummaryMocked: OrderSummary[] = [
    {
      orderStatus: 'created',
      countrySource: 'ES',
      ordersCount: 2,
      position: 1,
      selected: false
    },
    {
      orderStatus: 'validated',
      countrySource: 'ES',
      ordersCount: 3,
      position: 2,
      selected: false
    }
  ];
  let component: OrderSummaryComponent;
  let fixture: ComponentFixture<OrderSummaryComponent>;
  let mockedTypedService: OrderService;
  let mockService: OrderService;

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
  class MockLoadingSpinnerComponent { }

  @Component({
    selector: 'order-list',
    template: '<p>Order list</p>'
  })
  class MockOrderList {
    @Input() isSummary: boolean = true;
    @Input() formDirty: boolean = true;
  }
  @Component({ selector: 'mat-tab-nav-bar', template: '' })
  class MockTabNavBar { }

  @Component({ selector: 'a[mat-tab-link]', template: '' })
  class MockTabLink {
    @Input() tabPanel: any
  }

  let navServiceSpy: jasmine.SpyObj<NavigatorService>;
  let activatedRouteMock: any;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj(['summaryCriteriaChanged', 'criteriaChanged']);
    mockService.ordersSummary$ = of(ordersSummaryMocked);

    navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

    activatedRouteMock = {
      data: of({ isCancellations: false }),
      queryParamMap: of({
        get: (key: string) => {
          const params: any = {
            orderId: 'ORD123',
            dates: '2023-01-01',
            status: 'VALIDATED',
            countryCampaignId: 'CC01',
            pageNumber: '2',
            pageSize: '20'
          };
          return params[key];
        }
      })
    };

    await TestBed.configureTestingModule({
      declarations: [
        OrderSummaryComponent,
        MockOwnerComponent,
        MockLoadingSpinnerComponent,
        MockOrderList,
        MockTabNavBar,
        MockTabLink
      ],
      imports: [
        BrowserAnimationsModule,
        MatDialogModule,
        MatTableModule,
        NgChartsModule,
        MatPaginatorModule,
        MatDatepickerModule,
        MatFormFieldModule,
        MatNativeDateModule,
        MatIconModule,
        MatCheckboxModule,
        FormsModule,
        ReactiveFormsModule,
        RouterModule
      ],
      providers: [
        { provide: OrderService, useValue: mockService },
        { provide: NavigatorService, useValue: navServiceSpy },
        { provide: ActivatedRoute, useValue: activatedRouteMock },
        MsalService,
        DatePipe,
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
    }).compileComponents();

    fixture = TestBed.createComponent(OrderSummaryComponent);
    mockedTypedService = TestBed.inject(OrderService);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
  it('should draw the order summary states once the service is called', fakeAsync(() => {
    let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == false);
    let onlyStatusNames = status.map(x => (x.Description));
    let criteria = new OrdersCriteria('ES', 'ES', '', '',
      '', '', '', '', '', '', '', '', '', '', '', 1, 10, '', '',
      '', '', onlyStatusNames);
    mockedTypedService!.summaryCriteriaChanged(criteria);

    expect(component.ordersSummary?.length).toBe(ordersSummaryMocked.length);

    let table = fixture.debugElement.query(By.css('.summaryTable > .mat-tab-link-container > .mat-tab-list > .mat-tab-links'));
    let title = fixture.debugElement.query(By.css('.title'));
    if (title) {
      const titleHtml = title.nativeElement.firstChild;
      expect(titleHtml.innerText).toBe('Orders Summary');
    }
    else
      expect(title).toBeDefined();
    if (table) {
      const tableContainerHtml = table.nativeElement;
      expect(tableContainerHtml.children.length).toBe(ordersSummaryMocked.length);
    }
    else
      expect(table).toBeDefined();
  }));

  it('should update criteria and reset paginator on changeCriteria', () => {
    component.orderCriteria = new OrdersCriteria('ES', '', '', '', '', '', '', '', '', '', '', '', '', '', '', 0, 10, '', '', '', '', []);

    component.onChangeCriteria('VALIDATED');
    expect(component.currentStatus).toBe('VALIDATED');
    expect(mockedTypedService.criteriaChanged).toHaveBeenCalled();
  });

  it('should reset paginator and call buildSummaryTabs on onPerformSearch', () => {
    spyOn<any>(component, 'buildSummaryTabs');
    (component as any).onPerformSearch();
    expect(component.pageIndex).toBe(0);
    expect((component as any).buildSummaryTabs).toHaveBeenCalled();
  });


  it('should call authService.authorize on authorize', () => {
    const authSpy = jasmine.createSpyObj('AuthService', ['authorize']);
    authSpy.authorize.and.returnValue(true);
    (component as any).authService = authSpy;

    const result = component.authorize(1);
    expect(result).toBeTrue();
    expect(authSpy.authorize).toHaveBeenCalledWith(1);
  });

  it('should update state and call buildSummaryTabs on onChangeOrdersCancellations', () => {
    const event = { checked: true } as MatCheckboxChange;
    spyOn<any>(component, 'buildSummaryTabs');
    component.onChangeOrdersCancellations(event);
    expect(component.isOrdersCancellations).toBeTrue();
    expect(component.currentStatus).toBeUndefined();
    expect((component as any).buildSummaryTabs).toHaveBeenCalled();
  });

  it('should update form as dirty if data is different in onNewCriteria', () => {
    component.form = { form: jasmine.createSpyObj('NgForm', ['markAsDirty']) } as any;
    component.ownerId = 'OLD';
    component.countryId = 'OLD';
    component.marketplaceId = 'OLD';

    component.onNewCriteria({ ownerId: 'NEW', countryId: 'NEW', marketplaceId: 'NEW' });

    expect(component.ownerId).toBe('NEW');
    expect(component.countryId).toBe('NEW');
    expect(component.marketplaceId).toBe('NEW');
    expect(component.form?.form.markAsDirty).toHaveBeenCalled();
  });

  describe('ngOnInit behavior', () => {
    it('should call setPreviousUrl on navService and build tabs if executeQuery is true', () => {
      component['ownersService'] = {
        ownerComponentQueryParameterAction$: of({ executeQuery: true })
      } as any;

      fixture.detectChanges();

      expect(navServiceSpy.setPreviousUrl).toHaveBeenCalledWith(location.pathname);
      expect(component.isOrdersCancellations).toBeFalse();
      expect(component.filterOrderId).toBe('ORD123');
      expect(component.dates).toBe('2023-01-01');
      expect(component.currentStatus).toBe('VALIDATED');
      expect(component.filterCountryCampaignId).toBe('CC01');
      expect(component.pageIndex).toBe(2);
      expect(component.size).toBe(20);
      expect(mockService.summaryCriteriaChanged).toHaveBeenCalled();
    });

    it('should not call buildSummaryTabs if executeQuery is false', () => {
      component['ownersService'] = {
        ownerComponentQueryParameterAction$: of({ executeQuery: false })
      } as any;

      fixture.detectChanges();

      expect(navServiceSpy.setPreviousUrl).toHaveBeenCalledWith(location.pathname);
      expect(component.isOrdersCancellations).toBeFalse();
      expect(mockService.summaryCriteriaChanged).not.toHaveBeenCalled();
    });
  });

});


Me da este error:

[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [should draw the order summary states once the service is called](http://localhost:9876/context.html?spec=OrderSummaryComponent%20should%20draw%20the%20order%20summary%20states%20once%20the%20service%20is%20called)
Expected undefined to be 2.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:178:45)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:1702:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)