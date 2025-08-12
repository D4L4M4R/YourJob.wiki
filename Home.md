import { of, Subject } from 'rxjs';
import { FormGroup, FormControl } from '@angular/forms';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';

import { CampaignModificationGlobalSectionBase } from './campaign-modification-global-section-base';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';
import { CampaignModificationService } from '../campaign-modification.service';
import { CampaignModificationMapperService } from '../campaign-modification-mapper.service';
import { EnumStatusApiCall } from 'src/app/enums/enumStatusApiCall';
import { CarStatusTypes } from 'src/app/enums/enumCarStatusTypes';
import ConfirmDialogSimplyComponent from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import ConfirmDialogSummaryComponent from 'src/app/shared/confirm-dialog-summary/confirm-dialog-summary.component';
import { ResumeApiCallsDialogComponent } from 'src/app/shared/resume-api-calls-dialog/resume-api-calls-dialog.component';
import { AuthService } from 'src/app/core/auth.service';

// ------- Subclase mínima para instanciar la abstract -------
class TestGlobal extends CampaignModificationGlobalSectionBase {
  private _submitOk = true;
  setSubmitResult(v: boolean) { this._submitOk = v; }

  // abstract impls (no-ops salvo onSubmit controlable)
  protected initForm(): void {}
  protected onSubmit(): boolean { return this._submitOk; }
  protected markPristine(_: boolean): void {}
  protected loadInitialInformation(): void {}
  protected canDeactivate() { return of(true); }

  // Helpers para exponer métodos protegidos en tests (si hiciera falta)
  public _openConfirmDialog(isValid: boolean) { return (this as any).openConfirmDialog(isValid); }
  public _openGenericConfirmDialog(msg: string, btn: string | null, showNo = true) {
    return (this as any).openGenericConfirmDialog(msg, btn, showNo);
  }
  public _formatDateString(s?: string) { return (this as any).formatDateString(s); }
  public _formatDateStringToUniversal(s?: string) { return (this as any).formatDateStringToUniversal(s); }
  public _getFormGroup(c: any) { return (this as any).getFormGroup(c); }
  public _canDeactivateBase(valid: boolean, enabled: boolean) { return (this as any).canDeactivateBase(valid, enabled); }
  public _onSaveErrorSummary(err: any) { return (this as any).onSaveErrorSummary(err); }
}

// ------- Utils -------
function makeRouteWithResolved(resolvedData: any, level: 1 | 2): ActivatedRoute {
  if (level === 1) {
    return { parent: { data: of({ resolvedData }) } } as unknown as ActivatedRoute;
  }
  return { parent: { parent: { data: of({ resolvedData }) } } } as unknown as ActivatedRoute;
}

describe('CampaignModificationGlobalSectionBase', () => {
  let formStatusSvc: any;
  let cmService: any;
  let mapperSvc: any;
  let dialog: any;
  let auth: any;

  const datePipe = new DatePipe('es-ES');

  beforeEach(() => {
    // MatDialog.open -> MatDialogRef con afterClosed()
    dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);
    dialog.open.and.callFake((_comp: any, _cfg: any) => ({
      afterClosed: () => of(true),
    }));

    // FormStatusService: estados + streams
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

    // CampaignModificationService: llamadas API
    cmService = jasmine.createSpyObj<CampaignModificationService>(
      'CampaignModificationService',
      ['updateCampaignAllInfo', 'updateCampaignDetail']
    );

    // Mapper
    mapperSvc = jasmine.createSpyObj<CampaignModificationMapperService>(
      'CampaignModificationMapperService',
      ['mapDataToCampaignEdit', 'mapDataToCampaignCreation', 'mapCampaignModificationEntityToCampaignDetail']
    );

    auth = jasmine.createSpyObj<AuthService>('AuthService', ['hasModificationPermission']);
    auth.hasModificationPermission.and.returnValue(true);
  });

  it('ngOnInit (level 1): loads info and marks pristine when no error', () => {
    const route = makeRouteWithResolved(
      { error: null, campaignDetail: {}, campaignModificationEntity: {} },
      1
    );
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const spyLoad = spyOn<any>(comp, 'loadInitialInformation').and.callThrough();
    const spyPristine = spyOn<any>(comp, 'markPristine').and.callThrough();

    comp.ngOnInit();

    // recibe estados iniciales
    expect(formStatusSvc.getAllFormStatuses).toHaveBeenCalled();

    // actualización por formStatuses$
    const newStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);
    formStatusSvc.formStatuses$.next(newStatuses);

    // carga inicial
    expect(spyLoad).toHaveBeenCalled();
    expect(spyPristine).toHaveBeenCalledWith(false);
  });

  it('ngOnInit (level 2): when resolved error -> openDialog', () => {
    const route = makeRouteWithResolved(
      { error: { friendlyMessage: 'boom' } },
      2
    );
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Images, 2, auth);
    const spyOpenDialog = spyOn<any>(comp, 'openDialog').and.callThrough();

    comp.ngOnInit();

    expect(spyOpenDialog).toHaveBeenCalled(); // openDialog(error)
  });

  it('subscribes to sendAPI$ and calls API only when onSubmit returns true', () => {
    const route = makeRouteWithResolved(
      { error: null, campaignDetail: {}, campaignModificationEntity: {} },
      1
    );
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    // Preparar estado con "no cambios" -> mostrará "No changes are detected"
    (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, false]]);
    const spyOpenDialog = spyOn<any>(comp, 'openDialog').and.callThrough();

    comp.ngOnInit();

    // Caso 1: onSubmit => false -> no llama API
    comp.setSubmitResult(false);
    formStatusSvc.sendAPI$.next();
    expect(spyOpenDialog).not.toHaveBeenCalledWith('No changes are detected');

    // Caso 2: onSubmit => true y no hay cambios -> abre "No changes..."
    comp.setSubmitResult(true);
    formStatusSvc.sendAPI$.next();
    expect(spyOpenDialog).toHaveBeenCalledWith('No changes are detected');
  });

  it('ProcessPublishedCampaign path: all OK -> onSaveComplete, resetCalls y resumen', () => {
    const route = makeRouteWithResolved(
      {
        error: null,
        campaignDetail: { draft: true, campaignStatus: CarStatusTypes[CarStatusTypes.Published] },
        campaignModificationEntity: { images: [{}], leasingPrices: [], salePrices: [], loanPrices: [] }
      },
      1
    );
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    // Cambios en Metadata para entrar en callAPI
    (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);

    // Mapper devuelve edit
    mapperSvc.mapDataToCampaignEdit.and.returnValue({ some: 'edit' });

    // API devuelve todo OK (numérico OK)
    const ok = EnumStatusApiCall.OK;
    cmService.updateCampaignAllInfo.and.returnValue(of({
      campaign: { status: ok, message: 'ok' },
      images: { status: ok, message: 'ok' },
      lease: { status: ok, message: 'ok' },
      sale: { status: ok, message: 'ok' },
      loan: { status: ok, message: 'ok' }
    }));

    const spySaveComplete = spyOn<any>(comp, 'onSaveComplete').and.callThrough();
    const spyOpenResume = spyOn<any>(comp, 'openResumeCallApiDialog').and.callThrough();
    const spyResetFormStatuses = formStatusSvc.resetFormStatuses;

    comp.ngOnInit();
    comp.setSubmitResult(true);
    formStatusSvc.sendAPI$.next();

    expect(spySaveComplete).toHaveBeenCalled();
    expect(spyOpenResume).toHaveBeenCalled();
    // resetCalls: debe limpiar flags y si no hay KO, llamar resetFormStatuses
    expect(spyResetFormStatuses).toHaveBeenCalled();
    expect(mapperSvc.mapCampaignModificationEntityToCampaignDetail).toHaveBeenCalled();
    // Se ha abierto el diálogo resumen
    expect(dialog.open).toHaveBeenCalledWith(ResumeApiCallsDialogComponent, jasmine.any(Object));
  });

  it('ProcessPublishingErrorCampaign path: OK string -> onSaveComplete y resumen', () => {
    const route = makeRouteWithResolved(
      {
        error: null,
        campaignDetail: { campaignStatus: CarStatusTypes[CarStatusTypes.PublishingError] },
        campaignModificationEntity: {}
      },
      1
    );
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);

    mapperSvc.mapDataToCampaignCreation.and.returnValue({ creation: true });
    // Esta rama compara con string: EnumStatusApiCall[EnumStatusApiCall.OK] => "OK"
    cmService.updateCampaignDetail.and.returnValue(of({ status: EnumStatusApiCall[EnumStatusApiCall.OK], message: 'ok' }));

    const spySaveComplete = spyOn<any>(comp, 'onSaveComplete').and.callThrough();
    const spyOpenResume = spyOn<any>(comp, 'openResumeCallApiDialog').and.callThrough();

    comp.ngOnInit();
    comp.setSubmitResult(true);
    formStatusSvc.sendAPI$.next();

    expect(spySaveComplete).toHaveBeenCalled();
    expect(spyOpenResume).toHaveBeenCalled();
  });

  it('callAPI with wrong campaign status -> openDialog "Wrong status..."', () => {
    const route = makeRouteWithResolved(
      {
        error: null,
        campaignDetail: { campaignStatus: 'SomeOther' },
        campaignModificationEntity: { images: [{}] }
      },
      1
    );
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);
    const spyOpenDialog = spyOn<any>(comp, 'openDialog').and.callThrough();

    comp.ngOnInit();
    comp.setSubmitResult(true);
    formStatusSvc.sendAPI$.next();

    expect(spyOpenDialog).toHaveBeenCalledWith('Wrong status to process the modification.');
  });

  it('openConfirmDialog: when invalid -> opens generic confirm and returns its afterClosed', (done) => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const spyGeneric = spyOn<any>(comp, 'openGenericConfirmDialog').and.returnValue(of(false));

    comp._openConfirmDialog(false).subscribe(v => {
      expect(spyGeneric).toHaveBeenCalled();
      expect(v).toBeFalse();
      done();
    });
  });

  it('openConfirmDialog: when valid -> calls onSubmit and returns true', (done) => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const spySubmit = spyOn<any>(comp, 'onSubmit').and.returnValue(true);

    comp._openConfirmDialog(true).subscribe(v => {
      expect(spySubmit).toHaveBeenCalled();
      expect(v).toBeTrue();
      done();
    });
  });

  it('openGenericConfirmDialog: opens ConfirmDialogSimplyComponent and returns afterClosed', () => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const obs$ = comp._openGenericConfirmDialog('Msg', 'Yes', true);
    expect(dialog.open).toHaveBeenCalledWith(ConfirmDialogSimplyComponent, jasmine.any(Object));
    // should be an observable (we stubbed afterClosed to of(true))
    obs$.subscribe(v => expect(v).toBeTrue());
  });

  it('formatDateString and formatDateStringToUniversal', () => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const d = '2025-08-10T12:34:56Z';
    expect(comp._formatDateString(d)).toBe('2025-08-10');
    expect(comp._formatDateString(undefined)).toBeNull();

    expect(comp._formatDateStringToUniversal(d)).toBe('2025-08-10T00:00:00.0000000Z');
    expect(comp._formatDateStringToUniversal('')).toBeUndefined();
  });

  it('getFormGroup returns the same FormGroup', () => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
    const fg = new FormGroup({ a: new FormControl('x') });
    expect(comp._getFormGroup(fg)).toBe(fg);
  });

  it('canDeactivateBase: when enabled -> delegates to openConfirmDialog; when disabled -> true', (done) => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const spyConfirm = spyOn<any>(comp, 'openConfirmDialog').and.returnValue(of(false));

    comp._canDeactivateBase(true, true).subscribe(v => {
      expect(spyConfirm).toHaveBeenCalledWith(true);
      expect(v).toBeFalse();

      comp._canDeactivateBase(true, false).subscribe(v2 => {
        expect(v2).toBeTrue();
        done();
      });
    });
  });

  it('onSaveErrorSummary: 409 with JSON friendlyMessage -> openDialogSummary', () => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const spyOpenSummary = spyOn<any>(comp, 'openDialogSummary').and.callThrough();
    const spyOnSaveError = spyOn<any>(comp, 'onSaveError').and.stub(); // de ComponentBase

    const friendly = JSON.stringify({ field1: ['e1', 'e2'], field2: 'single' });
    comp._onSaveErrorSummary({ errorNumber: 409, friendlyMessage: friendly });

    expect(spyOpenSummary).toHaveBeenCalled();
    expect(spyOnSaveError).not.toHaveBeenCalled();
    expect(dialog.open).toHaveBeenCalledWith(ConfirmDialogSummaryComponent, jasmine.any(Object));
  });

  it('onSaveErrorSummary: non-409 -> generic onSaveError', () => {
    const route = makeRouteWithResolved({ error: null }, 1);
    const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

    const spyOnSaveError = spyOn<any>(comp, 'onSaveError').and.stub();
    comp._onSaveErrorSummary({ errorNumber: 500, friendlyMessage: 'x' });

    expect(spyOnSaveError).toHaveBeenCalled();
  });
});
