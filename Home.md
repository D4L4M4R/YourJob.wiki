import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { SpecialOffersWizardService } from './special-offers-wizard.service';
import { environment } from 'src/environments/environment';
import {
  SpecialOffersSearchVM,
  AllDataModel,
  CreateOrReplaceCampaignModel,
} from './special-offers-wizard';

describe('SpecialOffersWizardService', () => {
  let service: SpecialOffersWizardService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [SpecialOffersWizardService]
    });

    service = TestBed.inject(SpecialOffersWizardService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // asegura que no haya llamadas sin verificar
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should call CallToSearch with proper headers and URL', () => {
    const model: SpecialOffersSearchVM = new SpecialOffersSearchVM('123', 'ext456', 'PART', 'ES', 'chan');
    service.CallToSearch(model).subscribe(res => {
      expect(res).toBeTruthy();
    });

    const req = httpMock.expectOne(
      `${environment.uriSpecialOffers}AdvantageCodes/123?externalId=ext456`
    );
    expect(req.request.method).toBe('GET');
    expect(req.request.headers.get('x-saleschannel')).toBe('chan');
    expect(req.request.headers.get('x-partner')).toBe('PART');
    expect(req.request.headers.get('x-country')).toBe('ES');

    req.flush({}); // simulamos respuesta vacía pero válida
  });

  it('should emit value with saveUpdateCriteriaChanged (no HTTP call)', (done) => {
    const model = new CreateOrReplaceCampaignModel();
    model.externalId = 'ext789';
    model.partner = 'PART';
    model.country = 'ES';
    model.channel = 'chan';

    service.saveUpdate$.subscribe(data => {
      expect(data).toEqual(model);
      done();
    });

    service.saveUpdateCriteriaChanged(model);
  });

  it('should reset fields in emptyAllDataModel()', () => {
    const data = new AllDataModel();
    service.emptyAllDataModel(data);

    expect(data.advantageCodeModel).toBeDefined();
    expect(data.offersCreateViewModel).toBeDefined();
    expect(data.offersCreateEmptyOffersVM).toBeDefined();
    expect(data.specialOffersSearchVM.partner).toBe('ALD');
  });

  it('should reset fields in resetAllDataModel()', () => {
    const data = new AllDataModel();
    service.resetAllDataModel(data);

    expect(data.advantageCodeModel).toBeDefined();
    expect(data.offersCreateViewModel).toBeDefined();
    expect(data.offersCreateEmptyOffersVM).toBeDefined();
  });

  it('should return an empty offer', () => {
    const offer = service.emptyOffer();
    expect(offer.amount).toBe('');
    expect(offer.fuelTypes).toBe('');
    expect(offer.location).toBe('');
  });

  it('should return an empty text', () => {
    const text = service.emptyText();
    expect(text.culture).toBe('');
    expect(text.label).toBe('');
    expect(text.disclaimer).toBe('');
  });
});
