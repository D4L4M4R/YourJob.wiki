Lo tengo así:
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { PartnersService } from 'src/app/partners/partners.service';
import { environment } from 'src/environments/environment';
import { Marketplace } from '../owners/owner';
import { CarMarketplaceModel } from 'src/app/model/carMarketplaceModel';
import { of } from 'rxjs';
import { CarMarketplaceService } from './carMarketplace.service';

fdescribe('CarMarketplaceService', () => {
    let service: CarMarketplaceService;
    let httpMock: HttpTestingController;
    let mockPartnersService: jasmine.SpyObj<PartnersService>;

    beforeEach(() => {
        mockPartnersService = jasmine.createSpyObj('PartnersService', ['getPartnersCombo']);

        TestBed.configureTestingModule({
            imports: [HttpClientTestingModule],
            providers: [
                CarMarketplaceService,
                { provide: PartnersService, useValue: mockPartnersService }
            ]
        });

        service = TestBed.inject(CarMarketplaceService);
        httpMock = TestBed.inject(HttpTestingController);
    });

    afterEach(() => {
        httpMock.verify();
    });

    it('should be created', () => {
        expect(service).toBeTruthy();
    });

    it('should get car marketplaces list and map to Marketplace[]', () => {
        const mockResponse: CarMarketplaceModel[] = [
            {
                Id: 1, name: 'Amazon ES', marketplaceType: 'Amz',
                marketplaceDelegations: []
            },
            {
                Id: 2, name: 'Amazon DE', marketplaceType: 'Amz',
                marketplaceDelegations: []
            }
        ];

        service.GetCarmarketplacesList().subscribe(result => {
            expect(Array.isArray(result)).toBeTrue();
            expect((result as Marketplace[]).length).toBe(2);
            expect((result as Marketplace[])[0].value).toContain('$Amz');
        });

        const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}CarMarketplace`);
        expect(req.request.method).toBe('GET');
        req.flush(mockResponse);
    });

    it('should return full car marketplaces list', () => {
        const mockResponse: CarMarketplaceModel[] = [
            {
                Id: 1, name: 'Amazon ES', marketplaceType: 'Amz',
                marketplaceDelegations: []
            }
        ];

        service.GetCarmarketplacesFullList().subscribe(result => {
            expect(Array.isArray(result)).toBeTrue();
            expect((result as CarMarketplaceModel[])[0].name).toBe('Amazon ES');
        });

        const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}CarMarketplace`);
        expect(req.request.method).toBe('GET');
        req.flush(mockResponse);
    });

    it('should return static mock marketplaces for Mock, IDF and Amz types', () => {
        service.MapCombo('Mock').subscribe(list => {
            expect((list as Marketplace[]).length).toBe(1);
            expect((list as Marketplace[])[0].value).toBe('MOCK');
        });

        service.MapCombo('IDF').subscribe(list => {
            expect((list as Marketplace[])[0].value).toBe('IDF');
        });

        service.MapCombo('Amz').subscribe(list => {
            expect((list as Marketplace[]).length).toBeGreaterThan(1);
        });
    });

    it('should delegate to partnersService for Partner type', () => {
        const expected: Marketplace[] = [new Marketplace('', 'Partner1', 'P1')];
        mockPartnersService.getPartnersCombo.and.returnValue(of(expected));

        service.MapCombo('Partner').subscribe(result => {
            expect(result).toEqual(expected);
        });
    });

    it('should return empty list for unknown type', () => {
        spyOn(window, 'alert');
        service.MapCombo('Unknown').subscribe(list => {
            expect(Array.isArray(list)).toBeTrue();
            if (Array.isArray(list)) {
                expect(list.length).toBe(0);
                expect(window.alert).toHaveBeenCalledWith('No Marketplaces found. Please contact support');
            }
        });
    });
});

Y me da este error:

[CarMarketplaceService](http://localhost:9876/context.html?spec=CarMarketplaceService) > [should return static mock marketplaces for Mock, IDF and Amz types](http://localhost:9876/context.html?spec=CarMarketplaceService%20should%20return%20static%20mock%20marketplaces%20for%20Mock%2C%20IDF%20and%20Amz%20types)
Expected Function to be 'MOCK'.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/carMarketplace/carMarketplace.service.spec.ts:82:54)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)
Expected Function to be 'IDF'.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/carMarketplace/carMarketplace.service.spec.ts:86:54)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)
[CarMarketplaceService](http://localhost:9876/context.html?spec=CarMarketplaceService) > [should get car marketplaces list and map to Marketplace[]](http://localhost:9876/context.html?spec=CarMarketplaceService%20should%20get%20car%20marketplaces%20list%20and%20map%20to%20Marketplace%5B%5D)
Expected Function to contain '$Amz'.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/carMarketplace/carMarketplace.service.spec.ts:53:56)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)

