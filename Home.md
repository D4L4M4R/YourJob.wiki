De todo esto:

import { TestBed } from "@angular/core/testing";
import { PricingListService } from "./pricingList.service";
import { provideHttpClient, withInterceptorsFromDi } from "@angular/common/http";
import { provideHttpClientTesting } from "@angular/common/http/testing";
import { GridPricingHttp, PricingListCriteria } from "./Pricing";
import { of, throwError } from "rxjs";

fdescribe('PricingListService', () => {
    let service: PricingListService;

    beforeEach(() => {
        TestBed.configureTestingModule({
            providers: [
                provideHttpClient(withInterceptorsFromDi()),
                provideHttpClientTesting(),
            ]
        });
        service = TestBed.inject(PricingListService);
    });

    it('should be created', () => {
        expect(service).toBeTruthy();
    });

    it('should emit criteria when criteriaChanged is called', (done) => {
        const criteria = new PricingListCriteria(123);

        service.pricingListCriteriaAction$.subscribe(value => {
            expect(value).toEqual(criteria);
            done();
        });

        service.criteriaChanged(criteria);
    });

    it('should map and emit pricing list from HTTP response', (done) => {
        const mockResponse = {
            body: {
                id: 'abc',
                pricings: [
                    {
                        pricingId: '1',
                        mileageUnit: 'KM',
                        currency: 'EUR',
                        financeMode: 'Lease',
                        monthFee: 200,
                        termInMonths: 24,
                        yearKms: 15000,
                        downPayment: 1000
                    },
                    {
                        pricingId: '2',
                        mileageUnit: 'KM',
                        currency: 'EUR',
                        financeMode: 'Lease',
                        monthFee: 220,
                        termInMonths: 36,
                        yearKms: 20000,
                        downPayment: 1500
                    }
                ]
            }
        };

        spyOn(http, 'get').and.returnValue(of(mockResponse as any));

        service.pricingList$.subscribe(result => {
            expect(result.Id).toBe('abc');
            expect(result.Pricings.length).toBe(2);
            expect(result.Pricings[0].PriceMonth).toContain('€');
            done();
        });

        service.criteriaChanged({ Id: 123 });
    });

    it('should catch error when HTTP request fails in pricingList$', (done) => {
        const errorResponse = { status: 500 };

        spyOn(http, 'get').and.returnValue(
            throwError(() => errorResponse)
        );
        spyOn<any>(service, 'handleHttpErrorDeclarative').and.returnValue(of({ Id: null, Pricings: [] }));

        service.pricingList$.subscribe(result => {
            expect(result.Pricings.length).toBe(0);
            done();
        });

        service.criteriaChanged({ Id: 456 });
    });

    it('should fill prices correctly in fillPrices function', () => {
        const mock: GridPricingHttp[] = [
            {
                pricingId: '1',
                mileageUnit: 'KM',
                currency: 'EUR',
                financeMode: 'Lease',
                monthFee: 100,
                termInMonths: 12,
                yearKms: 10000,
                downPayment: 500,
                debitInterest: "",
                effectiveInterest: "",
                totalAmountToBePaid: "",
                excessMileageRate: "",
                underMileageRate: "",
                annualMileageUnit: ""
            },
            {
                pricingId: '2',
                mileageUnit: 'KM',
                currency: 'EUR',
                financeMode: 'Lease',
                monthFee: 150,
                termInMonths: 24,
                yearKms: 15000,
                downPayment: 1000,
                debitInterest: "",
                effectiveInterest: "",
                totalAmountToBePaid: "",
                excessMileageRate: "",
                underMileageRate: "",
                annualMileageUnit: ""
            }
        ];

        const result = (fillPrices as any)(mock);
        expect(result.length).toBe(2);
        expect(result[0].PriceMonth).toBe('100€');
        expect(result[1].Price).toContain('+50');
    });

});

Aquí:
spyOn(http, 'get').and.returnValue(of(mockResponse as any));
Me dice esto:
            expect(result.Id).toBe('abc');

Aquí:
spyOn(http, 'get').and.returnValue(
            throwError(() => errorResponse)
        );
Me dice esto:
            expect(result.Id).toBe('abc');


const result = (fillPrices as any)(mock);
Me dice esto:
Cannot find name 'fillPrices'.ts(2304)
