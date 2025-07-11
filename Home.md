import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { CarMarketplaceService } from './car-marketplace.service';
import { PartnersService } from 'src/app/partners/partners.service';
import { environment } from 'src/environments/environment';
import { Marketplace } from '../owners/owner';
import { CarMarketplaceModel } from 'src/app/model/carMarketplaceModel';
import { of } from 'rxjs';

describe('CarMarketplaceService', () => {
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
      { Id: 1, name: 'Amazon ES', marketplaceType: 'Amz' },
      { Id: 2, name: 'Amazon DE', marketplaceType: 'Amz' }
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
      { Id: 1, name: 'Amazon ES', marketplaceType: 'Amz' }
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
      expect(list.length).toBe(0);
      expect(window.alert).toHaveBeenCalledWith('No Marketplaces found. Please contact support');
    });
  });
});
