import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { OwnerService } from './owner.service';
import { environment } from 'src/environments/environment';
import { OwnerModel } from '../model/ownerModel';
import { EntityTrackerError } from '../core/entityTrackerError';

describe('OwnerService', () => {
  let service: OwnerService;
  let httpMock: HttpTestingController;

  const API_URL = `${environment.omegaConsoleAPIUrl}Owners/`;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [OwnerService]
    });

    service = TestBed.inject(OwnerService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should retrieve all owners', () => {
    const dummyOwners: OwnerModel[] = [
      new OwnerModel(1, 'ES', 'España', 'es', 'tenant1', 'sub1'),
      new OwnerModel(2, 'FR', 'France', 'fr', 'tenant2', 'sub2')
    ];

    service.getOwners().subscribe((data) => {
      expect(data).toEqual(dummyOwners);
    });

    const req = httpMock.expectOne(API_URL);
    expect(req.request.method).toBe('GET');
    req.flush(dummyOwners);
  });

  it('should retrieve one owner by code', () => {
    const dummyOwner = new OwnerModel(1, 'ES', 'España', 'es', 'tenant1', 'sub1');

    service.getOwner('ES').subscribe((data) => {
      expect((data as OwnerModel).countryCode).toBe('ES');
    });

    const req = httpMock.expectOne(`${API_URL}ES`);
    expect(req.request.method).toBe('GET');
    req.flush(dummyOwner);
  });

  it('should return new OwnerModel if code is 0', () => {
    service.getOwner('0').subscribe((data) => {
      expect((data as OwnerModel).Id).toBe(0);
    });

    httpMock.expectNone(`${API_URL}0`);
  });

  it('should save a new owner', () => {
    const owner = new OwnerModel(0, 'DE', 'Germany', 'de', 'tenant3', 'sub3');

    service.saveOwner(owner).subscribe((data) => {
      expect(data).toEqual(owner);
    });

    const req = httpMock.expectOne(API_URL);
    expect(req.request.method).toBe('POST');
    req.flush(owner);
  });

  it('should update an owner', () => {
    const owner = new OwnerModel(1, 'ES', 'España', 'es', 'tenant1', 'sub1');

    service.updateOwner(owner).subscribe((data) => {
      expect(data).toEqual(owner);
    });

    const req = httpMock.expectOne(`${API_URL}ES`);
    expect(req.request.method).toBe('PUT');
    req.flush(owner);
  });

  it('should delete an owner', () => {
    service.deleteOwner('ES').subscribe((data) => {
      expect(data).toBeUndefined();
    });

    const req = httpMock.expectOne(`${API_URL}ES`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

  it('should delete owner info', () => {
    service.deleteOwnerInfo('ES').subscribe((data) => {
      expect(data).toBeUndefined();
    });

    const req = httpMock.expectOne(`${API_URL}ES/CampaignInfo`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

  it('should handle error on getOwners', () => {
    service.getOwners().subscribe({
      next: () => fail('should have failed'),
      error: (err) => {
        expect(err instanceof EntityTrackerError).toBeTrue();
      }
    });

    const req = httpMock.expectOne(API_URL);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should handle error on getOwner', () => {
    service.getOwner('ES').subscribe({
      next: () => fail('should have failed'),
      error: (err) => {
        expect(err instanceof EntityTrackerError).toBeTrue();
      }
    });

    const req = httpMock.expectOne(`${API_URL}ES`);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should handle error on saveOwner', () => {
    const owner = new OwnerModel(0, 'XX', '', '', '', '');

    service.saveOwner(owner).subscribe({
      next: () => fail('should have failed'),
      error: (err) => {
        expect(err instanceof EntityTrackerError).toBeTrue();
      }
    });

    const req = httpMock.expectOne(API_URL);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should handle error on updateOwner', () => {
    const owner = new OwnerModel(1, 'XX', '', '', '', '');

    service.updateOwner(owner).subscribe({
      next: () => fail('should have failed'),
      error: (err) => {
        expect(err instanceof EntityTrackerError).toBeTrue();
      }
    });

    const req = httpMock.expectOne(`${API_URL}XX`);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should handle error on deleteOwner', () => {
    service.deleteOwner('XX').subscribe({
      next: () => fail('should have failed'),
      error: (err) => {
        expect(err instanceof EntityTrackerError).toBeTrue();
      }
    });

    const req = httpMock.expectOne(`${API_URL}XX`);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });

  it('should handle error on deleteOwnerInfo', () => {
    service.deleteOwnerInfo('XX').subscribe({
      next: () => fail('should have failed'),
      error: (err) => {
        expect(err instanceof EntityTrackerError).toBeTrue();
      }
    });

    const req = httpMock.expectOne(`${API_URL}XX/CampaignInfo`);
    req.flush('error', { status: 500, statusText: 'Server Error' });
  });
});
