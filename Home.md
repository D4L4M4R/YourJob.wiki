import { TestBed } from '@angular/core/testing';
import { CountriesService } from './countries.service';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { Country } from './country';
import { environment } from 'src/environments/environment';

describe('CountriesService', () => {
  let service: CountriesService;
  let httpMock: HttpTestingController;
  const baseUrl = environment.omegaConsoleAPIUrl + 'Owners';

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [CountriesService]
    });
    service = TestBed.inject(CountriesService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should fetch all countries', () => {
    const mockResponse: Country[] = [{ OwnerCode: 'ES', CountryCode: 'ES', Name: 'Spain' }];
    service.getAllCountries('ES').subscribe(response => {
      expect(response.body).toEqual(mockResponse);
    });

    const req = httpMock.expectOne(`${baseUrl}/ES/Countries`);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse);
  });

  it('should fetch one country', () => {
    const mockCountry: Country = { OwnerCode: 'ES', CountryCode: 'FR', Name: 'France' };
    service.getOneCountry('ES', 'FR').subscribe(data => {
      expect(data).toEqual(mockCountry);
    });

    const req = httpMock.expectOne(`${baseUrl}/ES/Countries/FR`);
    expect(req.request.method).toBe('GET');
    req.flush(mockCountry);
  });

  it('should delete a country', () => {
    service.deleteCountry('ES', 'FR').subscribe(response => {
      expect(response).toBeUndefined();
    });

    const req = httpMock.expectOne(`${baseUrl}/ES/Countries/FR`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

  it('should save a country', () => {
    const mockCountry: Country = {
      OwnerCode: 'ES',
      CountryCode: 'DE',
      Name: 'Germany',
      Locale: 'de',
      Active: true,
      UseIDFFunnel: false
    };

    service.saveCountry(mockCountry).subscribe(data => {
      expect(data).toEqual(mockCountry);
    });

    const req = httpMock.expectOne(`${baseUrl}/ES/Countries`);
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(mockCountry);
    req.flush(mockCountry);
  });

  it('should update a country', () => {
    const updatedCountry: Country = {
      OwnerCode: 'ES',
      CountryCode: 'DE',
      Name: 'Germany Updated',
      Locale: 'de',
      Active: true,
      UseIDFFunnel: false
    };

    service.updateCountry(updatedCountry).subscribe(data => {
      expect(data).toEqual(updatedCountry);
    });

    const req = httpMock.expectOne(`${baseUrl}/ES/Countries/DE`);
    expect(req.request.method).toBe('PUT');
    expect(req.request.body).toEqual(updatedCountry);
    req.flush(updatedCountry);
  });
});
