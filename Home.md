import { TestBed } from '@angular/core/testing';
import { PricingService } from './pricing-modification.service';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { environment } from 'src/environments/environment';
import { EnumStatusApiCall } from 'src/app/enums/enumStatusApiCall';

describe('PricingService', () => {
  let service: PricingService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [PricingService]
    });

    service = TestBed.inject(PricingService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });


  it('should not call HTTP DELETE if hasChanged is false', () => {
    service.deletePricings('123', '456', 'ES', false, false).subscribe(response => {
      expect(response.status).toBe(EnumStatusApiCall.NoCall);
      expect(response.message).toBe(EnumStatusApiCall.NoCall);
    });

    httpMock.expectNone(`${environment.uriOmega}Campaigns/123/Marketplaces/456/Prices?countrySource=ES`);
  });

  it('should call DELETE with correct URL when draft is false', () => {
    const campaignId = '123';
    const marketplaceId = '456';
    const countrySource = 'ES';
    const draft = false;

    service.deletePricings(campaignId, marketplaceId, countrySource, true, draft).subscribe();

    const req = httpMock.expectOne(`${environment.uriOmega}Campaigns/123/Marketplaces/456/Prices?countrySource=ES`);
    expect(req.request.method).toBe('DELETE');
    req.flush({});
  });

  it('should call DELETE with correct URL when draft is true', () => {
    const campaignId = '123';
    const marketplaceId = '456';
    const countrySource = 'ES';
    const draft = true;

    service.deletePricings(campaignId, marketplaceId, countrySource, true, draft).subscribe();

    const req = httpMock.expectOne(`${environment.uriOmega}Campaigns/drafts/123/Marketplaces/456/Prices?countrySource=ES`);
    expect(req.request.method).toBe('DELETE');
    req.flush({});
  });


  it('should call PUT with correct URL and body when draft is false', () => {
    const campaignId = '123';
    const marketplaceId = '456';
    const countrySource = 'ES';
    const draft = false;
    const mockBody = { some: 'data' };

    service.updatePricings(campaignId, marketplaceId, mockBody as any, countrySource, draft).subscribe();

    const req = httpMock.expectOne(`${environment.uriOmega}Campaigns/123/Marketplaces/456/Prices?countrySource=ES`);
    expect(req.request.method).toBe('PUT');
    expect(req.request.body).toEqual(mockBody);
    expect(req.request.headers.get('Content-Type')).toBe('application/json');
    req.flush({});
  });

  it('should call PUT with correct URL when draft is true', () => {
    const campaignId = '123';
    const marketplaceId = '456';
    const countrySource = 'ES';
    const draft = true;
    const mockBody = { salePrices: [], pricings: [], loanPrices: [] };

    service.updatePricings(campaignId, marketplaceId, mockBody as any, countrySource, draft).subscribe();

    const req = httpMock.expectOne(`${environment.uriOmega}Campaigns/drafts/123/Marketplaces/456/Prices?countrySource=ES`);
    expect(req.request.method).toBe('PUT');
    req.flush({});
  });
});
