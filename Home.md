import { of, Subject } from 'rxjs';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';
import { FormGroup, FormControl } from '@angular/forms';

import { CampaignModificationGlobalSectionBase } from './campaign-modification-global-section-base';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';
import { CampaignModificationService } from '../campaign-modification.service';
import { CampaignModificationMapperService } from '../campaign-modification-mapper.service';
import ConfirmDialogSimplyComponent from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import ConfirmDialogSummaryComponent from 'src/app/shared/confirm-dialog-summary/confirm-dialog-summary.component';
import { AuthService } from 'src/app/core/auth.service';

// ---------- Minimal subclass just to instantiate ----------
class TestGlobal extends CampaignModificationGlobalSectionBase {
  private _submitOk = true;
  setSubmitResult(v: boolean) { this._submitOk = v; }

  protected initForm(): void {}
  protected onSubmit(): boolean { return this._submitOk; }
  protected markPristine(_: boolean): void {}
  protected loadInitialInformation(): void {}
  protected canDeactivate() { return of(true); }

  // expose protected helpers for simple testing
  public _openConfirmDialog(v: boolean) { return (this as any).openConfirmDialog(v); }
  public _openGenericConfirmDialog(m: string, b: string | null, s = true) { return (this as any).openGenericConfirmDialog(m, b, s); }
  public _formatDateString(s?: string) { return (this as any).formatDateString(s); }
  public _formatDateStringToUniversal(s?: string) { return (this as any).formatDateStringToUniversal(s); }
  public _getFormGroup(c: any) { return (this as any).getFormGroup(c); }
  public _canDeactivateBase(valid: boolean, enabled: boolean) { return (this as any).canDeactivateBase(valid, enabled); }
  public _onSaveErrorSummary(err: any) { return (this as any).onSaveErrorSummary(err); }
}

function routeWithResolved(resolvedData: any, level: 1 | 2): ActivatedRoute {
  if (level === 1) return { parent: { data: of({ resolvedData }) } } as any;
  return { parent: { parent: { data: of({ resolvedData }) } } } as any;
}

describe('CampaignModificationGlobalSectionBase (simple)', () => {
  let dialog: any;
  let formStatusSvc: any;
  let cmService: any;
  let mapperSvc: any;
  let auth: any;
  const datePipe = new DatePipe('es-ES');

  beforeEach(() => {
    dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);
    dialog.open.and.callFake((_c: any, _cfg: any) => ({ afterClosed: () => of(true) }));

    formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>(
      'CampaignModificationFormStatusService',
      ['getAllFormStatuses', 'setFormStatuses', 'resetFormStatuses']
    );
    formStatusSvc.formStatuses$ = new Subject<Map<TabType, boolean>>();
    formStatusSvc.sendAPI$ = new Subject<void>();
    formStatusSvc.getAllFormStatuses.and.returnValue(
      new Map<TabType, boolean>([
        [TabType.Metadata, false],
        [TabType.Images, false],
        [TabType.LeasingPrices, false],
        [TabType.SalePrices, false],
        [TabType.LoanPrices, false],
        [TabType.Notes, false],
      ])
    );

    // no usamos llamadas de API en esta versión simple
    cmService = {} as CampaignModificationService;
    mapperSvc = {} as CampaignModificationMapperService;

    auth = jasmine.createSpyObj<AuthService>('AuthService', ['hasModificationPermission']);
    (auth.hasModificationPermission as jasmine.Spy).and.returnValue(true);
  });

  it('should init (level 1) and load info when no error', () => {
    const route = routeWithResolved({ error: null, campaignDetail: {}, campaignModificationEntity: {} }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const spyLoad = spyOn<any>(comp, 'loadInitialInformation').and.callThrough();
    const spyPristine = spyOn<any>(comp, 'markPristine').and.callThrough();

    comp.ngOnInit();
    expect(formStatusSvc.getAllFormStatuses).toHaveBeenCalled();

    // simulate statuses change
    formStatusSvc.formStatuses$.next(new Map<TabType, boolean>([[TabType.Metadata, true]]));
    expect(spyLoad).toHaveBeenCalled();
    expect(spyPristine).toHaveBeenCalledWith(false);
  });

  it('should init (level 2) and open error dialog when resolved has error', () => {
    const route = routeWithResolved({ error: { msg: 'x' } }, 2);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Images, 2, auth);
    const spyOpen = spyOn<any>(comp, 'openDialog').and.callThrough();

    comp.ngOnInit();
    expect(spyOpen).toHaveBeenCalled();
  });

  it('should subscribe to sendAPI$ and show "No changes" when submit ok but no modified tabs', () => {
    const route = routeWithResolved({ error: null, campaignDetail: {}, campaignModificationEntity: {} }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const spyOpen = spyOn<any>(comp, 'openDialog').and.callThrough();

    (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, false]]);
    comp.ngOnInit();
    comp.setSubmitResult(true);

    formStatusSvc.sendAPI$.next(); // triggers callAPI -> no changes
    expect(spyOpen).toHaveBeenCalledWith('No changes are detected');
  });

  it('should unsubscribe on ngOnDestroy', () => {
    const route = routeWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    comp.ngOnInit();

    const s1 = formStatusSvc.formStatuses$.subscribe();
    const s2 = formStatusSvc.sendAPI$.subscribe();
    (comp as any).sub = s1;
    (comp as any).sub3 = s2;

    spyOn(s1, 'unsubscribe').and.callThrough();
    spyOn(s2, 'unsubscribe').and.callThrough();

    comp.ngOnDestroy();
    expect(s1.unsubscribe).toHaveBeenCalled();
    expect(s2.unsubscribe).toHaveBeenCalled();
  });

  it('openConfirmDialog: invalid opens generic confirm; valid calls onSubmit and returns true', (done) => {
    const route = routeWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const spyGeneric = spyOn<any>(comp, 'openGenericConfirmDialog').and.returnValue(of(false));
    comp._openConfirmDialog(false).subscribe(v1 => {
      expect(spyGeneric).toHaveBeenCalled();
      expect(v1).toBeFalse();

      const spySubmit = spyOn<any>(comp, 'onSubmit').and.returnValue(true);
      comp._openConfirmDialog(true).subscribe(v2 => {
        expect(spySubmit).toHaveBeenCalled();
        expect(v2).toBeTrue();
        done();
      });
    });
  });

  it('openGenericConfirmDialog opens ConfirmDialogSimplyComponent', () => {
    const route = routeWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const obs$ = comp._openGenericConfirmDialog('Msg', 'Yes', true);
    expect(dialog.open).toHaveBeenCalledWith(ConfirmDialogSimplyComponent, jasmine.any(Object));
    obs$.subscribe(v => expect(v).toBeTrue());
  });

  it('formatters and getFormGroup', () => {
    const route = routeWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const s = '2025-08-10T12:34:56Z';
    expect(comp._formatDateString(s)).toBe('2025-08-10');
    expect(comp._formatDateString(undefined)).toBeNull();
    expect(comp._formatDateStringToUniversal(s)).toBe('2025-08-10T00:00:00.0000000Z');
    expect(comp._formatDateStringToUniversal('')).toBeUndefined();

    const fg = new FormGroup({ a: new FormControl('x') });
    expect(comp._getFormGroup(fg)).toBe(fg);
  });

  it('canDeactivateBase: enabled delegates to openConfirmDialog; disabled returns true', (done) => {
    const route = routeWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const spyConfirm = spyOn<any>(comp, 'openConfirmDialog').and.returnValue(of(false));

    comp._canDeactivateBase(true, true).subscribe(v1 => {
      expect(spyConfirm).toHaveBeenCalledWith(true);
      expect(v1).toBeFalse();

      comp._canDeactivateBase(true, false).subscribe(v2 => {
        expect(v2).toBeTrue();
        done();
      });
    });
  });

  it('onSaveErrorSummary: 409 with JSON uses openDialogSummary; non-409 uses onSaveError', () => {
    const route = routeWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const spyOpenSummary = spyOn<any>(comp, 'openDialogSummary').and.callThrough();
    const spyOnSaveError = spyOn<any>(comp, 'onSaveError').and.stub();

    const friendly = JSON.stringify({ fieldA: ['e1'], fieldB: 'e2' });
    comp._onSaveErrorSummary({ errorNumber: 409, friendlyMessage: friendly });
    expect(spyOpenSummary).toHaveBeenCalled();
    expect(dialog.open).toHaveBeenCalledWith(ConfirmDialogSummaryComponent, jasmine.any(Object));

    comp._onSaveErrorSummary({ errorNumber: 500, friendlyMessage: 'x' });
    expect(spyOnSaveError).toHaveBeenCalled();
  });
});
