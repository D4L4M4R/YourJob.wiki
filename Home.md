tengo esto:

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



  beforeEach(async () => {

    mockService = jasmine.createSpyObj(['summaryCriteriaChanged', 'criteriaChanged']);
    mockService.ordersSummary$ = of(ordersSummaryMocked);

    await TestBed.configureTestingModule({
      declarations: [OrderSummaryComponent, MockOwnerComponent, MockLoadingSpinnerComponent, MockOrderList, MockTabNavBar, MockTabLink],
      imports: [BrowserAnimationsModule, MatDialogModule, MatTableModule, NgChartsModule,
        MatPaginatorModule, MatDatepickerModule, MatFormFieldModule, MatNativeDateModule, MatIconModule, MatCheckboxModule,
        FormsModule, ReactiveFormsModule, RouterModule],
      providers: [
        {
          provide: OrderService, useValue: mockService
        },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({ resolvedData: { campaignDetail: {}, error: null } }),
              parent: {
                data: of({ resolvedData: { campaignDetail: {}, error: null } })
              }
            }
          }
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
      const navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);
      const mockOwnerData = { executeQuery: true };

      const routeMock = {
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

      const mockOrderService = {
        ordersSummary$: of([
          { orderStatus: 'VALIDATED', ordersCount: 5 },
          { orderStatus: 'DELIVERED', ordersCount: 3 }
        ]),
        criteriaChanged: jasmine.createSpy('criteriaChanged'),
        summaryCriteriaChanged: jasmine.createSpy('summaryCriteriaChanged')
      };

      component['ownersService'] = {
        ownerComponentQueryParameterAction$: of(mockOwnerData)
      } as any;

      component.ngOnInit();

      expect(navServiceSpy.setPreviousUrl).toHaveBeenCalledWith(location.pathname);
      expect(component.isOrdersCancellations).toBeFalse();
      expect(component.filterOrderId).toBe('ORD123');
      expect(component.dates).toBe('2023-01-01');
      expect(component.currentStatus).toBe('VALIDATED');
      expect(component.filterCountryCampaignId).toBe('CC01');
      expect(component.pageIndex).toBe(2);
      expect(component.size).toBe(20);
      expect(mockOrderService.summaryCriteriaChanged).toHaveBeenCalled();
    });

    it('should not call buildSummaryTabs if executeQuery is false', () => {
      const navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);
      const routeMock = {
        data: of({ isCancellations: true }),
        queryParamMap: of({ get: () => null })
      };

      const mockOrderService = {
        ordersSummary$: of([]),
        criteriaChanged: jasmine.createSpy('criteriaChanged'),
        summaryCriteriaChanged: jasmine.createSpy('summaryCriteriaChanged')
      };

      component['ownersService'] = {
        ownerComponentQueryParameterAction$: of({ executeQuery: false })
      } as any;

      component.ngOnInit();

      expect(navServiceSpy.setPreviousUrl).toHaveBeenCalled();
      expect(component.isOrdersCancellations).toBeTrue();
      expect(mockOrderService.summaryCriteriaChanged).not.toHaveBeenCalled();
    });
  });

});


Y me dice esto:

[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [ngOnInit behavior](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior) > [should call setPreviousUrl on navService and build tabs if executeQuery is true](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior%20should%20call%20setPreviousUrl%20on%20navService%20and%20build%20tabs%20if%20executeQuery%20is%20true)
Expected spy NavigatorService.setPreviousUrl to have been called with:
  [ '/context.html' ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:259:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected '' to be 'ORD123'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:261:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected '' to be '2023-01-01'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:262:31)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected undefined to be 'VALIDATED'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:263:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected '' to be 'CC01'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:264:49)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 0 to be 2.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:265:35)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 10 to be 20.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:266:30)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy summaryCriteriaChanged to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:267:55)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [ngOnInit behavior](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior) > [should not call buildSummaryTabs if executeQuery is false](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior%20should%20not%20call%20buildSummaryTabs%20if%20executeQuery%20is%20false)
Expected spy NavigatorService.setPreviousUrl to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:289:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected false to be true.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:290:47)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [ngOnInit behavior](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior)
TypeError: You provided 'undefined' where a stream was expected. You can provide an Observable, Promise, ReadableStream, Array, AsyncIterable, or Iterable.
    at createInvalidObservableTypeError (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/throwUnobservableError.js:2:12)
    at innerFrom (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:37:43)
    at onNext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/operators/switchMap.js:14:22)
    at OperatorSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/operators/OperatorSubscriber.js:13:21)
    at OperatorSubscriber.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:31:18)
    at Observable._subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:51:24)
    at Observable._trySubscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:37:25)
    at cb (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:31:30)
    at errorContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/errorContext.js:19:9)
    at Observable.subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:22:21)
TypeError: You provided 'undefined' where a stream was expected. You can provide an Observable, Promise, ReadableStream, Array, AsyncIterable, or Iterable.
    at createInvalidObservableTypeError (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/throwUnobservableError.js:2:12)
    at innerFrom (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:37:43)
    at onNext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/operators/switchMap.js:14:22)
    at OperatorSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/operators/OperatorSubscriber.js:13:21)
    at OperatorSubscriber.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:31:18)
    at Observable._subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:51:24)
    at Observable._trySubscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:37:25)
    at cb (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:31:30)
    at errorContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/errorContext.js:19:9)
    at Observable.subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:22:21)