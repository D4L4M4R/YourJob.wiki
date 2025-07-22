Ahora lo tengo así:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG, MsalService } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { DatePipe } from '@angular/common';
import { MatPaginatorModule } from '@angular/material/paginator';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { SharedModule } from 'src/app/shared/shared.module';
import { MatTableModule } from '@angular/material/table';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatSelectModule } from '@angular/material/select';
import { MatNativeDateModule } from '@angular/material/core';
import { MatIconModule } from '@angular/material/icon';
import { MatSortModule } from '@angular/material/sort';
import { MatTabsModule } from '@angular/material/tabs';
import { MatInputModule } from '@angular/material/input';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatFormFieldModule } from '@angular/material/form-field';
import { OrderService } from '../orders.service';
import { AllOrderDataModel, Order, OrderExchangeDTO } from '../order';
import { Step2OrderExchangeComponent } from './step2OrderExchange.component';
import { of, throwError } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute, Router, RouterModule } from '@angular/router';

fdescribe('Step2OrderExchangeComponent', () => {

    let allOrderDataModelError = new AllOrderDataModel();
    allOrderDataModelError!.error = "error";
    allOrderDataModelError!.result = undefined;

    let allOrderDataModelResult = new AllOrderDataModel();
    allOrderDataModelResult!.error = undefined;
    allOrderDataModelResult!.result = "result";

    let component: Step2OrderExchangeComponent;
    let fixture: ComponentFixture<Step2OrderExchangeComponent>;
    let mockedTypedService: OrderService;
    let mockNavigatorService: jasmine.SpyObj<NavigatorService>;
    let mockService: jasmine.SpyObj<OrderService>;

    it('should ok', async () => {

        mockService = jasmine.createSpyObj('OrderService', ['exchange', 'stepCriteriaChanged']);

        mockNavigatorService = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

        await TestBed.configureTestingModule({
            declarations: [Step2OrderExchangeComponent],
            imports: [MatDialogModule, FormsModule, ReactiveFormsModule, MatPaginatorModule, BrowserAnimationsModule, RouterModule,
                SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
                MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
            providers: [
                {
                    provide: OrderService, useValue: mockService
                },
                {
                    provide: NavigatorService, useValue: mockNavigatorService
                },
                { provide: DatePipe, useClass: DatePipe },
                {
                    provide: ActivatedRoute,
                    useValue: {
                        snapshot: {
                            queryParams: {}
                        },
                        parent: {
                            data: of({
                                resolvedData: {
                                    allOrderDataModel: {
                                        leftOrder: { id: 123, owner: 'OWNER' },
                                        rightOrder: undefined
                                    }
                                }
                            })
                        }
                    }
                },
                DatePipe,
                //NavigatorService,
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
                provideHttpClientTesting()
            ]
        })
            .compileComponents();

        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        mockedTypedService = TestBed.inject(OrderService);
        component = fixture.componentInstance;
        fixture.detectChanges();

        let orderExchangeDTO = new OrderExchangeDTO();
        orderExchangeDTO.cancelOrder = false;
        orderExchangeDTO.omegaId = "omegaId";
        orderExchangeDTO.countrySource = "owner";
        orderExchangeDTO.marketplaceOrderId = "mkOrderId";
        orderExchangeDTO.status = "newStatus";
        orderExchangeDTO.reason = "reason";

        mockedTypedService!.exchange(orderExchangeDTO);

        expect(component.allOrderDataModel?.error).toBe(allOrderDataModelResult.error);
        expect(component.allOrderDataModel?.result).toBe(allOrderDataModelResult.result);
    });

    it('should fail', async () => {

        mockService = jasmine.createSpyObj('OrderService', ['exchange']);

        mockNavigatorService = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

        await TestBed.configureTestingModule({
            declarations: [Step2OrderExchangeComponent],
            imports: [MatDialogModule, FormsModule, ReactiveFormsModule, RouterTestingModule, MatPaginatorModule, BrowserAnimationsModule,
                SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
                MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
            providers: [
                {
                    provide: OrderService, useValue: mockService
                },
                { provide: DatePipe, useClass: DatePipe },
                DatePipe,
                {
                    provide: NavigatorService, useValue: mockNavigatorService
                },
                {
                    provide: ActivatedRoute,
                    useValue: {
                        paramMap: of({ get: () => 'mockMarketplaceId' }),
                        parent: {
                            data: of({ resolvedData: { campaignDetail: {}, error: null, allOrderDataModel: { leftOrder: { campaignInfo: { campaignName: null } }, error: 'error' } } })

                        },
                        snapshot: {
                            queryParams: { newStatus: null, reason: null }
                        }
                    }
                },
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
                provideHttpClientTesting()
            ]
        })
            .compileComponents();

        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        mockedTypedService = TestBed.inject(OrderService);
        component = fixture.componentInstance;
        fixture.detectChanges();

        let orderExchangeDTO = new OrderExchangeDTO();
        orderExchangeDTO.cancelOrder = false;
        orderExchangeDTO.omegaId = "omegaId";
        orderExchangeDTO.countrySource = "owner";
        orderExchangeDTO.marketplaceOrderId = "mkOrderId";
        orderExchangeDTO.status = "newStatus";
        orderExchangeDTO.reason = "reason";

        mockedTypedService!.exchange(orderExchangeDTO);

        expect(component.allOrderDataModel?.error).toBe(allOrderDataModelError.error);
        expect(component.allOrderDataModel?.result).toBe(allOrderDataModelError.result);
    });

    it('should call stepCriteriaChanged with "2" on ngAfterViewInit', async () => {
        mockService = jasmine.createSpyObj('OrderService', ['exchange', 'stepCriteriaChanged']);
        mockNavigatorService = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

        await TestBed.configureTestingModule({
            declarations: [Step2OrderExchangeComponent],
            imports: [RouterTestingModule],
            providers: [
                { provide: OrderService, useValue: mockService },
                { provide: NavigatorService, useValue: mockNavigatorService },
                {
                    provide: ActivatedRoute,
                    useValue: {
                        snapshot: { queryParams: {} },
                        parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
                    }
                }
            ]
        }).compileComponents();

        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();

        component.ngAfterViewInit();

        expect(mockService.stepCriteriaChanged).toHaveBeenCalledWith("2");
    });

    it('should navigate to step1 if rightOrder is undefined', async () => {
        const router = TestBed.inject(Router);
        const navigateSpy = spyOn(router, 'navigate').and.stub();

        const routeMock = {
            snapshot: { queryParams: {} },
            parent: {
                data: of({
                    resolvedData: {
                        allOrderDataModel: {
                            leftOrder: { id: 123, owner: 'OWNER' },
                            rightOrder: undefined
                        }
                    }
                })
            }
        };

        await TestBed.overrideProvider(ActivatedRoute, { useValue: routeMock }).compileComponents();

        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();

        expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
    });

    it('should clear rightOrder and navigate to step1 on onClickBack', () => {
        const router = TestBed.inject(Router);
        const navigateSpy = spyOn(router, 'navigate').and.stub();

        const leftOrder = { id: 123, owner: 'OWNER' };
        const rightOrder = { mkOrderId: 'MKID', owner: 'OWNER' };

        component.allOrderDataModel = {
            leftOrder,
            rightOrder,
            result: undefined,
            error: undefined
        } as any;

        component.onClickBack();

        expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
        expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
    });

    it('should navigate with queryParams on exchange error', () => {
        const router = TestBed.inject(Router);
        const navigateSpy = spyOn(router, 'navigate').and.stub();

        const errorResponse = new EntityTrackerError();
        errorResponse.friendlyMessage = "Some error";

        component.allOrderDataModel = {
            leftOrder: { id: 1, omegaId: 'omegaId', owner: 'OWNER' },
            rightOrder: { mkOrderId: 'MKID', owner: 'OWNER' }
        } as any;

        component.cancelOldOrder = false;
        component.newStatus = "DELIVERED";
        component.reason = "Out of stock";

        mockService.exchange.and.returnValue(throwError(() => errorResponse));

        component.exchange();

        expect(component.allOrderDataModel!.error).toBe("Some error");
        expect(component.allOrderDataModel!.result).toBeUndefined();
        expect(navigateSpy).toHaveBeenCalledWith(
            ['/orders', 1, 'OWNER', 'exchange', 'step3'],
            {
                queryParams: {
                    newStatus: 'DELIVERED',
                    cancelOldOrder: false,
                    reason: 'Out of stock'
                }
            }
        );
    });

});

Y me da estos errores:

[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should clear rightOrder and navigate to step1 on onClickBack](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20clear%20rightOrder%20and%20navigate%20to%20step1%20on%20onClickBack)
TypeError: Cannot set properties of undefined (setting 'allOrderDataModel')
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:260:36)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should ok](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20ok)
TypeError: Cannot read properties of undefined (reading 'campaignName')
    at templateFn (ng:///Step2OrderExchangeComponent.js:94:124)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13777:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewIfAttached (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13953:5)
    at detectChangesInComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13942:5)
    at detectChangesInChildComponents (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14006:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13831:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewWhileDirty (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13688:9)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should navigate to step1 if rightOrder is undefined](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20navigate%20to%20step1%20if%20rightOrder%20is%20undefined)
Error: Cannot override provider when the test module has already been instantiated. Make sure you are not using `inject` before `overrideProvider`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.overrideProvider (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2018:14)
    at TestBedImpl.overrideProvider (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1824:37)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:244:23)
    at Generator.next (<anonymous>)
    at asyncGeneratorStep (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:3:1)
    at _next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:17:1)
    at executor (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:22:1)
    at new ZoneAwarePromise (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:2702:25)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@babel/runtime/helpers/esm/asyncToGenerator.js:14:1)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should call stepCriteriaChanged with "2" on ngAfterViewInit](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20call%20stepCriteriaChanged%20with%20%222%22%20on%20ngAfterViewInit)
NullInjectorError: R3InjectorError(DynamicTestModule)[DatePipe -> DatePipe]: 
  NullInjectorError: No provider for DatePipe!
error properties: Object({ ngTempTokenPath: null, ngTokenPath: [ 'DatePipe', 'DatePipe' ] })
    at NullInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:1663:27)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at R3Injector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:3109:33)
    at ChainedInjector.get (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5454:36)
    at lookupTokenUsingModuleInjector (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5807:39)
    at getOrCreateInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:5855:12)
    at ɵɵdirectiveInject (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:11933:19)
    at NodeInjectorFactory.factory (ng:///Step2OrderExchangeComponent/ɵfac.js:6:45)
    at getNodeInjectable (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:6067:44)
    at createRootComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:16916:35)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should navigate with queryParams on exchange error](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20navigate%20with%20queryParams%20on%20exchange%20error)
TypeError: Cannot read properties of undefined (reading 'subscribe')
    at Step2OrderExchangeComponent.exchange (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2OrderExchange.component.ts:68:68)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:291:19)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>


Me lo corriges?
