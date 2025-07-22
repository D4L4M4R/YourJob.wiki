Teniendo esto:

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
import { of } from 'rxjs';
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

        mockService = jasmine.createSpyObj('OrderService', ['exchange']);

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
                {
                    provide: ActivatedRoute,
                    useValue: {
                        paramMap: of({ get: () => 'mockMarketplaceId' }),
                        parent: {
                            data: of({ resolvedData: { campaignDetail: {}, error: null, allOrderDataModel: { leftOrder: { campaignInfo: { campaignName: null } }, result: 'result' } } })

                        },
                        snapshot: {
                            queryParams: { newStatus: null, reason: null }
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

    it('should call stepCriteriaChanged with "2" on ngAfterViewInit', () => {
        const stepSpy = spyOn(mockService, 'stepCriteriaChanged');
        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();

        component.ngAfterViewInit();
        expect(stepSpy).toHaveBeenCalledWith("2");
    });

    it('should navigate to step1 if rightOrder is undefined', () => {
        const router = TestBed.inject(Router);
        const navigateSpy = spyOn(router, 'navigate');
        const leftOrder = { id: 123, owner: 'OWNER' };

        component['route'] = {
            snapshot: { queryParams: {} },
            parent: {
                data: of({
                    resolvedData: {
                        allOrderDataModel: {
                            leftOrder,
                            rightOrder: undefined
                        }
                    }
                })
            }
        } as any;

        component.ngOnInit();

        expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
    });

    it('should clear rightOrder and navigate to step1 on onClickBack', () => {
        const router = TestBed.inject(Router);
        const navigateSpy = spyOn(router, 'navigate');
        const leftOrder:Order = {
            id: 123, owner: 'OWNER',
            accountName: undefined,
            mkItemOrderId: undefined,
            orderStatus: undefined,
            countryURI: undefined,
            locale: undefined,
            omegaId: undefined,
            guidIdentification: undefined,
            numberPlate: undefined,
            iban: undefined,
            insuranceReference: undefined,
            startDate: null,
            countryValidationDate: null,
            estimatedDeliveryDate: null,
            kmatDelivery: undefined,
            vehicleReadinessDate: null,
            defaultCountryUri: undefined,
            cancelationReason: undefined,
            amazonBillingAgreementId: undefined,
            mkOrderId: undefined,
            countryMarketplaceId: undefined,
            marketplace: undefined,
            customerName: undefined,
            customer: undefined,
            alert: null,
            orderHeaderPurchaseDate: null,
            orderHeaderTimeAgoPurchaseDate: undefined,
            orderHeaderLastUpdateDate: null,
            timeAgoValidationDate: undefined,
            lastUpdateOmega: null,
            previousOrderStatus: undefined,
            contractId: undefined,
            quantity: null,
            orderHeaderAlert: null,
            orderPartnerCustomAttributes: [],
            returnInformation: undefined,
            campaignInfo: undefined,
            marketplaceType: undefined,
            orderPricingInfo: undefined,
            plateNumber: undefined
        };
        const rightOrder: Order = {
            mkOrderId: 'MKID', owner: 'OWNER',
            id: undefined,
            accountName: undefined,
            mkItemOrderId: undefined,
            orderStatus: undefined,
            countryURI: undefined,
            locale: undefined,
            omegaId: undefined,
            guidIdentification: undefined,
            numberPlate: undefined,
            iban: undefined,
            insuranceReference: undefined,
            startDate: null,
            countryValidationDate: null,
            estimatedDeliveryDate: null,
            kmatDelivery: undefined,
            vehicleReadinessDate: null,
            defaultCountryUri: undefined,
            cancelationReason: undefined,
            amazonBillingAgreementId: undefined,
            countryMarketplaceId: undefined,
            marketplace: undefined,
            customerName: undefined,
            customer: undefined,
            alert: null,
            orderHeaderPurchaseDate: null,
            orderHeaderTimeAgoPurchaseDate: undefined,
            orderHeaderLastUpdateDate: null,
            timeAgoValidationDate: undefined,
            lastUpdateOmega: null,
            previousOrderStatus: undefined,
            contractId: undefined,
            quantity: null,
            orderHeaderAlert: null,
            orderPartnerCustomAttributes: [],
            returnInformation: undefined,
            campaignInfo: undefined,
            marketplaceType: undefined,
            orderPricingInfo: undefined,
            plateNumber: undefined
        };

        component.allOrderDataModel = { leftOrder, rightOrder, result: undefined, error: undefined };
        component.onClickBack();

        expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
        expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
    });

    it('should navigate with queryParams on exchange error', () => {
        const router = TestBed.inject(Router);
        const navigateSpy = spyOn(router, 'navigate');

        const errorResponse = new EntityTrackerError();
        errorResponse.friendlyMessage = "Some error";

        component.allOrderDataModel = {
            leftOrder: { id: 1, omegaId: 'omegaId', owner: 'OWNER' },
            rightOrder: { mkOrderId: 'MKID', owner: 'OWNER' }
        } as any;

        component.cancelOldOrder = false;
        component.newStatus = "DELIVERED";
        component.reason = "Out of stock";

        mockService.exchange.and.returnValue(of(errorResponse).pipe(() => { throw errorResponse }));

        component.exchange();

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


Me da estos errores:

[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should navigate to step1 if rightOrder is undefined](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20navigate%20to%20step1%20if%20rightOrder%20is%20undefined)
TypeError: Cannot set properties of undefined (setting 'route')
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:205:27)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should clear rightOrder and navigate to step1 on onClickBack](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20clear%20rightOrder%20and%20navigate%20to%20step1%20on%20onClickBack)
Expected spy navigate to have been called with:
  [ [ '/orders', 123, 'OWNER', 'exchange', 'step1' ] ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:316:29)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should call stepCriteriaChanged with "2" on ngAfterViewInit](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20call%20stepCriteriaChanged%20with%20%222%22%20on%20ngAfterViewInit)
Error: <spyOn> : stepCriteriaChanged() method does not exist
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:191:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should navigate with queryParams on exchange error](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20navigate%20with%20queryParams%20on%20exchange%20error)
[object Object] thrown