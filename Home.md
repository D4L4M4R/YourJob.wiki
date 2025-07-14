import { TestBed } from '@angular/core/testing';
import { PartnersService } from './partners.service';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { Partner } from './partner';
import { EntityTrackerError } from '../core/entityTrackerError';
import { environment } from 'src/environments/environment';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { Marketplace } from '../shared/owners/owner';

describe('PartnersService', () => {
  let service: PartnersService;
  let httpTestingController: HttpTestingController;

  const baseUrl = `${environment.uriPartner}partners`;

  const mockPartner: Partner = {
    id: '1',
    Code: 'CODE1',
    name: 'Partner 1',
    locale: 'es-ES',
    CountrySource: 'ES',
    countryURL: 'url',
    isSync: false,
    settings: { key1: 'value1' },
    tenant: 'tenant1',
    waitForValidation: false
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        PartnersService,
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting()
      ]
    });

    service = TestBed.inject(PartnersService);
    httpTestingController = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpTestingController.verify();
  });

  it('should return partners from getPartners', () => {
    service.getPartners().subscribe(data => {
      expect(data).toEqual([mockPartner]);
    });

    const req = httpTestingController.expectOne(baseUrl);
    expect(req.request.method).toBe('GET');
    req.flush([mockPartner]);
  });

  it('should return error from getPartners on failure', () => {
    service.getPartners().subscribe({
      next: () => fail('Expected error'),
      error: (error) => {
        expect(error).toBeTruthy();
      }
    });

    const req = httpTestingController.expectOne(baseUrl);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should return combo partners from getPartnersCombo', () => {
    service.getPartnersCombo().subscribe(data => {
      const marketplaces = data as Marketplace[];
      expect(marketplaces.length).toBe(1);
      expect(marketplaces[0].text).toBe(mockPartner.name);
      expect(marketplaces[0].value).toBe(mockPartner.Code);
    });

    const req = httpTestingController.expectOne(baseUrl);
    expect(req.request.method).toBe('GET');
    req.flush([mockPartner]);
  });

  it('should return error from getPartnersCombo on failure', () => {
    service.getPartnersCombo().subscribe({
      next: () => fail('Expected error'),
      error: (error) => expect(error).toBeTruthy()
    });

    const req = httpTestingController.expectOne(baseUrl);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should return empty partner from getPartner when code is "0"', () => {
    service.getPartner('0').subscribe(data => {
      const partner = data as Partner;
      expect(partner.id).toBe('0');
    });
  });

  it('should return partner from getPartner', () => {
    service.getPartner('123').subscribe(data => {
      expect(data).toEqual(mockPartner);
    });

    const req = httpTestingController.expectOne(`${baseUrl}/123`);
    expect(req.request.method).toBe('GET');
    req.flush(mockPartner);
  });

  it('should return error from getPartner on failure', () => {
    service.getPartner('123').subscribe({
      next: () => fail('Expected error'),
      error: (error) => expect(error).toBeTruthy()
    });

    const req = httpTestingController.expectOne(`${baseUrl}/123`);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should save partner with savePartner', () => {
    service.savePartner(mockPartner).subscribe(data => {
      expect(data).toEqual(mockPartner);
    });

    const req = httpTestingController.expectOne(baseUrl);
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(mockPartner);
    req.flush(mockPartner);
  });

  it('should return error from savePartner on failure', () => {
    service.savePartner(mockPartner).subscribe({
      next: () => fail('Expected error'),
      error: (error) => expect(error).toBeTruthy()
    });

    const req = httpTestingController.expectOne(baseUrl);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should update partner with updatePartner', () => {
    service.updatePartner(mockPartner).subscribe(data => {
      expect(data).toEqual(mockPartner);
    });

    const req = httpTestingController.expectOne(baseUrl);
    expect(req.request.method).toBe('PUT');
    expect(req.request.body).toEqual(mockPartner);
    req.flush(mockPartner);
  });

  it('should return error from updatePartner on failure', () => {
    service.updatePartner(mockPartner).subscribe({
      next: () => fail('Expected error'),
      error: (error) => expect(error).toBeTruthy()
    });

    const req = httpTestingController.expectOne(baseUrl);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should delete partner with deletePartner', () => {
    service.deletePartner('123').subscribe(data => {
      expect(data).toBeUndefined();
    });

    const req = httpTestingController.expectOne(`${baseUrl}/123`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

  it('should return error from deletePartner on failure', () => {
    service.deletePartner('123').subscribe({
      next: () => fail('Expected error'),
      error: (error) => expect(error).toBeTruthy()
    });

    const req = httpTestingController.expectOne(`${baseUrl}/123`);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });
});
