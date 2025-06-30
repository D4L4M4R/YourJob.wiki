import { TestBed } from '@angular/core/testing';
import { CampaignModificationFormStatusService, TabType } from './campaign-modification-form-status.service';
import { take } from 'rxjs/operators';

describe('CampaignModificationFormStatusService', () => {
  let service: CampaignModificationFormStatusService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CampaignModificationFormStatusService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should emit on sendAPI$', (done) => {
    service.sendAPI$ .pipe(take(1)).subscribe(value => {
      expect(value).toBe('');
      done();
    });
    service.sendAPI();
  });

  it('should set and get form status correctly', () => {
    service.setFormStatuses(TabType.Metadata, true);
    expect(service.getFormStatuses(TabType.Metadata)).toBeTrue();
  });

  it('should return all form statuses', () => {
    service.setFormStatuses(TabType.Images, false);
    const allStatuses = service.getAllFormStatuses();
    expect(allStatuses.get(TabType.Images)).toBeFalse();
  });

  it('should reset all form statuses', () => {
    service.setFormStatuses(TabType.LoanPrices, true);
    service.resetFormStatuses();
    const allStatuses = service.getAllFormStatuses();
    expect(allStatuses.size).toBe(0);
  });

  it('should emit on formStatuses$ when setting a new status', (done) => {
    service.formStatuses$.pipe(take(1)).subscribe(map => {
      expect(map.get(TabType.SalePrices)).toBeTrue();
      done();
    });
    service.setFormStatuses(TabType.SalePrices, true);
  });

  it('should not emit again when setting false to an already-false form', (done) => {
    let emitted = false;

    service.setFormStatuses(TabType.Notes, false);

    service.formStatuses$.pipe(take(1)).subscribe(() => {
      emitted = true;
    });

    service.setFormStatuses(TabType.Notes, false);

    setTimeout(() => {
      expect(emitted).toBeFalse(); // No debería emitir de nuevo
      done();
    }, 100);
  });
});
