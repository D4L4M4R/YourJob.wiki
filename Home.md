import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { CountryDelegationService } from './countryDelegation.service';
import { CountryDelegation } from './countryDelegation';
import { environment } from 'src/environments/environment';

describe('CountryDelegationService', () => {
  let service: CountryDelegationService;
  let httpMock: HttpTestingController;

  const mockDelegation: CountryDelegation = {
    id: 1,
    countrySource: 'ES',
    marketplaceCode: 'AMZ',
    countryDestination: 'FR'
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [CountryDelegationService]
    });
    service = TestBed.inject(CountryDelegationService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should get all country delegations', () => {
    service.getAllCountryDelegation('ES').subscribe(response => {
      expect(response.body).toEqual([mockDelegation]);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/CountryDelegations`);
    expect(req.request.method).toBe('GET');
    req.flush([mockDelegation]);
  });

  it('should get one country delegation', () => {
    service.getOneCountryDelegation('ES', '1').subscribe(data => {
      expect(data).toEqual(mockDelegation);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/CountryDelegations/1`);
    expect(req.request.method).toBe('GET');
    req.flush(mockDelegation);
  });

  it('should delete country delegation', () => {
    service.deleteCountryDelegation('ES', 1).subscribe(data => {
      expect(data).toBeUndefined();
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/CountryDelegations/1`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

  it('should save country delegation', () => {
    service.saveCountryDelegation(mockDelegation).subscribe(data => {
      expect(data).toEqual(mockDelegation);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/CountryDelegations`);
    expect(req.request.method).toBe('POST');
    req.flush(mockDelegation);
  });

  it('should update country delegation', () => {
    service.updateCountryDelegation(mockDelegation).subscribe(data => {
      expect(data).toEqual(mockDelegation);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/CountryDelegations/1`);
    expect(req.request.method).toBe('PUT');
    req.flush(mockDelegation);
  });

  it('should get marketplace delegations', () => {
    const mockDelegations = [{ marketplaceCode: 'AMZ', delegated: true }];
    service.getMarketplaceDelegations().subscribe(data => {
      expect(data).toEqual(mockDelegations);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}MarketplaceDelegations`);
    expect(req.request.method).toBe('GET');
    req.flush(mockDelegations);
  });
});
