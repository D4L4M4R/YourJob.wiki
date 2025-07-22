import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Step2OrderExchangeComponent } from './step2OrderExchange.component';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of, throwError, Subscription } from 'rxjs';
import { DatePipe } from '@angular/common';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MatDialogModule } from '@angular/material/dialog';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { Order } from '../order';

fdescribe('Step2OrderExchangeComponent', () => {
    let component: Step2OrderExchangeComponent;
    let fixture: ComponentFixture<Step2OrderExchangeComponent>;
    let mockOrderService: any;
    let mockRouter: any;
    let mockRoute: any;

    const leftOrder: Order = {
        id: 123, owner: 'OWNER', omegaId: 'OID',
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
        campaignInfo: {
            campaignName: 'Test campaign',
            campaignCountryId: '',
            campaignParentBrandModel: '',
            campaignGroupEngineType: '',
            campaignGroupConfiguration: '',
            campaignOmegaId: ''
        },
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
        campaignInfo: {
            campaignName: 'Test campaign 2',
            campaignCountryId: '',
            campaignParentBrandModel: '',
            campaignGroupEngineType: '',
            campaignGroupConfiguration: '',
            campaignOmegaId: ''
        },
        marketplaceType: undefined,
        orderPricingInfo: undefined,
        plateNumber: undefined
    };

    beforeEach(async () => {
        mockOrderService = jasmine.createSpyObj('OrderService', ['exchange', 'stepCriteriaChanged']);
        mockRouter = jasmine.createSpyObj('Router', ['navigate']);
        mockRoute = {
            snapshot: {
                queryParams: {
                    newStatus: 'DELIVERED',
                    cancelOldOrder: true,
                    reason: 'Broken'
                }
            },
            parent: {
                data: of({
                    resolvedData: {
                        allOrderDataModel: {
                            leftOrder,
                            rightOrder
                        }
                    }
                })
            }
        };

        await TestBed.configureTestingModule({
            declarations: [Step2OrderExchangeComponent],
            providers: [
                { provide: OrderService, useValue: mockOrderService },
                { provide: NavigatorService, useValue: {} },
                { provide: ActivatedRoute, useValue: mockRoute },
                { provide: Router, useValue: mockRouter },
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
            ],
            imports: [MatDialogModule]
        }).compileComponents();

        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();
    });

    it('should initialize and read queryParams on ngOnInit', () => {
        expect(component.newStatus).toBe('DELIVERED');
        expect(component.cancelOldOrder).toBeTrue();
        expect(component.reason).toBe('Broken');
        expect(component.allOrderDataModel).toBeDefined();
    });

    it('should navigate to step1 if rightOrder is undefined', () => {
        mockRoute.parent.data = of({
            resolvedData: {
                allOrderDataModel: {
                    leftOrder,
                    rightOrder: undefined
                }
            }
        });
        fixture = TestBed.createComponent(Step2OrderExchangeComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();

        component.ngOnInit();

        expect(mockRouter.navigate).toHaveBeenCalledWith([
            '/orders', 123, 'OWNER', 'exchange', 'step1'
        ]);
    });

    it('should call stepCriteriaChanged in ngAfterViewInit', () => {
        component.ngAfterViewInit();
        // simulate timer
        jasmine.clock().install();
        jasmine.clock().tick(1);
        expect(mockOrderService.stepCriteriaChanged).toHaveBeenCalledWith("2");
        jasmine.clock().uninstall();
    });

    it('should navigate to step1 and clear rightOrder in onClickBack()', () => {
        component.allOrderDataModel = { leftOrder, rightOrder } as any;
        component.onClickBack();
        expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
        expect(mockRouter.navigate).toHaveBeenCalledWith([
            '/orders', 123, 'OWNER', 'exchange', 'step1'
        ]);
    });

    it('should handle successful exchange', () => {
        component.allOrderDataModel = { leftOrder, rightOrder } as any;
        component.newStatus = 'DELIVERED';
        component.reason = 'Test reason';
        component.cancelOldOrder = false;

        mockOrderService.exchange.and.returnValue(of({}));

        component.exchange();

        expect(component.allOrderDataModel?.result).toBe('Order changed correctly');
        expect(mockRouter.navigate).toHaveBeenCalledWith([
            '/orders', 123, 'OWNER', 'exchange', 'step3'
        ]);
    });

    it('should handle failed exchange', () => {
        const error = new EntityTrackerError();
        error.friendlyMessage = 'Some error';
        component.allOrderDataModel = { leftOrder, rightOrder } as any;
        component.newStatus = 'DELIVERED';
        component.reason = 'Out of stock';
        component.cancelOldOrder = false;

        mockOrderService.exchange.and.returnValue(throwError(() => error));

        component.exchange();

        expect(component.allOrderDataModel?.error).toBe('Some error');
        expect(component.allOrderDataModel?.result).toBeUndefined();
        expect(mockRouter.navigate).toHaveBeenCalledWith(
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

    it('should unsubscribe on destroy', () => {
        const fakeSub = new Subscription();
        const fakeExchangeSub = new Subscription();
        component.sub = fakeSub;
        component.exchangeSub = fakeExchangeSub;
        const unsubSpy1 = spyOn(fakeSub, 'unsubscribe');
        const unsubSpy2 = spyOn(fakeExchangeSub, 'unsubscribe');

        component.ngOnDestroy();

        expect(unsubSpy1).toHaveBeenCalled();
        expect(unsubSpy2).toHaveBeenCalled();
    });
});

Y me dice esto:

[Step2OrderExchangeComponent](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent) > [should call stepCriteriaChanged in ngAfterViewInit](http://localhost:9876/context.html?spec=Step2OrderExchangeComponent%20should%20call%20stepCriteriaChanged%20in%20ngAfterViewInit)
Expected spy OrderService.stepCriteriaChanged to have been called with:
  [ '2' ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderExchange/step2orderExchange.component.spec.ts:208:54)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
