Con esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Step2OrderExchangeComponent } from './step2OrderExchange.component';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { Order } from '../order';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';

// Mocks comunes
const leftOrder: Order = {
    id: 123, owner: 'OWNER', omegaId: 'omegaId',
    accountName: undefined,
    mkItemOrderId: undefined,
    orderStatus: undefined,
    countryURI: undefined,
    locale: undefined,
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

let mockService: jasmine.SpyObj<OrderService>;
let mockNavigatorService: jasmine.SpyObj<NavigatorService>;

const createComponent = async (routeMock: any = null): Promise<ComponentFixture<Step2OrderExchangeComponent>> => {
    mockService = jasmine.createSpyObj('OrderService', ['exchange', 'stepCriteriaChanged']);
    mockNavigatorService = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

    await TestBed.configureTestingModule({
        declarations: [Step2OrderExchangeComponent],
        providers: [
            { provide: OrderService, useValue: mockService },
            { provide: NavigatorService, useValue: mockNavigatorService },
            { provide: DatePipe, useClass: DatePipe },
            { provide: ActivatedRoute, useValue: routeMock },
            { provide: Router, useValue: jasmine.createSpyObj('Router', ['navigate']) },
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

    const fixture = TestBed.createComponent(Step2OrderExchangeComponent);
    fixture.detectChanges();
    return fixture;
};

fdescribe('Step2OrderExchangeComponent', () => {
    let fixture: ComponentFixture<Step2OrderExchangeComponent>;
    let component: Step2OrderExchangeComponent;
    let router: Router;

    describe('ngAfterViewInit', () => {
        it('should call stepCriteriaChanged with "2"', async () => {
            fixture = await createComponent({
                snapshot: { queryParams: {} },
                parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
            });
            component = fixture.componentInstance;
            component.ngAfterViewInit();
            expect(mockService.stepCriteriaChanged).toHaveBeenCalledWith("2");
        });
    });

    describe('onClickBack()', () => {
        it('should clear rightOrder and navigate to step1', async () => {
            fixture = await createComponent({
                snapshot: { queryParams: {} },
                parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
            });
            component = fixture.componentInstance;
            router = TestBed.inject(Router);
            const navigateSpy = spyOn(router, 'navigate');

            component.allOrderDataModel = {
                leftOrder,
                rightOrder,
                result: undefined,
                error: undefined
            };

            component.onClickBack();
            expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
            expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
        });
    });

    describe('ngOnInit()', () => {
        it('should navigate to step1 if rightOrder is undefined', async () => {
            const routeMock = {
                snapshot: { queryParams: {} },
                parent: {
                    data: of({ resolvedData: { allOrderDataModel: { leftOrder, rightOrder: undefined } } })
                }
            };

            fixture = await createComponent(routeMock);
            router = TestBed.inject(Router);
            expect(router.navigate).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
        });
    });

    describe('exchange()', () => {
        it('should navigate to step3 on success', async () => {
            fixture = await createComponent({
                snapshot: { queryParams: {} },
                parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
            });
            component = fixture.componentInstance;
            router = TestBed.inject(Router);

            mockService.exchange.and.returnValue(of(undefined));

            component.allOrderDataModel = { leftOrder, rightOrder } as any;
            component.newStatus = 'DELIVERED';
            component.reason = 'Out of stock';
            component.cancelOldOrder = false;

            component.exchange();
            expect(router.navigate).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step3']);
        });

        it('should navigate with queryParams on error', async () => {
            fixture = await createComponent({
                snapshot: { queryParams: {} },
                parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
            });
            component = fixture.componentInstance;
            router = TestBed.inject(Router);

            const error = new EntityTrackerError();
            error.friendlyMessage = 'Some error';
            mockService.exchange.and.returnValue(throwError(() => error));

            component.allOrderDataModel = { leftOrder, rightOrder } as any;
            component.newStatus = 'DELIVERED';
            component.reason = 'Out of stock';
            component.cancelOldOrder = false;

            component.exchange();

            expect(component.allOrderDataModel?.error).toBe('Some error');
            expect(router.navigate).toHaveBeenCalledWith(
                ['/orders', 123, 'OWNER', 'exchange', 'step3'],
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
});


Me da estos errores:

[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [ngAfterViewInit](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20ngAfterViewInit) > [should call stepCriteriaChanged with "2"](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20ngAfterViewInit%20should%20call%20stepCriteriaChanged%20with%20%222%22)
TypeError: Cannot read properties of undefined (reading 'campaignInfo')
    at templateFn (ng:///Step2OrderExchangeComponent.js:94:111)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13777:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewIfAttached (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13953:5)
    at detectChangesInComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13942:5)
    at detectChangesInChildComponents (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14006:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13831:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewWhileDirty (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13688:9)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [exchange()](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20exchange()) > [should navigate with queryParams on error](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20exchange()%20should%20navigate%20with%20queryParams%20on%20error)
TypeError: Cannot read properties of undefined (reading 'campaignInfo')
    at templateFn (ng:///Step2OrderExchangeComponent.js:94:111)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13777:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewIfAttached (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13953:5)
    at detectChangesInComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13942:5)
    at detectChangesInChildComponents (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14006:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13831:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewWhileDirty (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13688:9)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [exchange()](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20exchange()) > [should navigate to step3 on success](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20exchange()%20should%20navigate%20to%20step3%20on%20success)
TypeError: Cannot read properties of undefined (reading 'campaignInfo')
    at templateFn (ng:///Step2OrderExchangeComponent.js:94:111)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13777:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewIfAttached (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13953:5)
    at detectChangesInComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13942:5)
    at detectChangesInChildComponents (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14006:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13831:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewWhileDirty (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13688:9)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [onClickBack()](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20onClickBack()) > [should clear rightOrder and navigate to step1](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20onClickBack()%20should%20clear%20rightOrder%20and%20navigate%20to%20step1)
TypeError: Cannot read properties of undefined (reading 'campaignInfo')
    at templateFn (ng:///Step2OrderExchangeComponent.js:94:111)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13777:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewIfAttached (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13953:5)
    at detectChangesInComponent (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13942:5)
    at detectChangesInChildComponents (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14006:9)
    at refreshView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13831:13)
    at detectChangesInView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13993:9)
    at detectChangesInViewWhileDirty (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13688:9)
[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [ngOnInit()](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20ngOnInit()) > [should navigate to step1 if rightOrder is undefined](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20ngOnInit()%20should%20navigate%20to%20step1%20if%20rightOrder%20is%20undefined)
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
    at detectChangesInViewWhileDirty (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/c