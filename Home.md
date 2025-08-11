import { FormControl, FormGroup } from '@angular/forms';
import { of, Subject } from 'rxjs';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';

import { CampaignModificationSectionBase } from './campaign-modification-section-base';
import { CampaignModificationGlobalSectionBase } from './campaign-modification-global-section-base';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';
import { CampaignModificationService } from '../campaign-modification.service';
import { CampaignModificationMapperService } from '../campaign-modification-mapper.service';
import { MapperCampaignDataService } from '../mapper-campaign-data-service';
import { AuthService } from 'src/app/core/auth.service';

// --------- Mocks simples ----------
class DialogMock {} // no se usa directamente en este archivo
class RouteMock {}  // idem

class FormStatusServiceMock {
  setFormStatuses = jasmine.createSpy('setFormStatuses');
}

class CampaignModificationServiceMock {
  loadInfoTrigger = new Subject<void>();
}

class MapperCampaignDataServiceMock {
  UndoSecondaryInfo = jasmine.createSpy('UndoSecondaryInfo');
}

class CampaignModificationMapperServiceMock {}

class AuthServiceMock {}

// --------- Subclase concreta para testear el abstract ----------
class TestSection extends CampaignModificationSectionBase {
  // Alternador de permisos simulando la policy del padre
  private _canModify = true;
  setCanModify(v: boolean) { this._canModify = v; }

  // Exponemos helpers protegidos del padre cuando haga falta
  public callCheckManagementPolicy() { this.checkManagementPolicy(); }

  // Simulamos lo que haría el padre/base
  // NOTA: en tests hacemos spyOn<any>(instance, 'canDeactivateBase') y spyOn(instance as any, 'hasModificationPermission')
  protected override hasModificationPermission(): boolean {
    return this._canModify;
  }

  // Habilitamos acceso a métodos protegidos para poder espiar/verificar fácilmente
  public _markDirty(markTouched: boolean) { (this as any).markDirty(markTouched); }
  public _markPristine(markTouched: boolean) { (this as any).markPristine(markTouched); }
  public _markAllAsTouched() { (this as any).markAllAsTouched(); }

  // Exponemos onUndoChanges para el test
  public _onUndoChanges() { (this as any).onUndoChanges(); }
}

// --------- Suite ----------
describe('CampaignModificationSectionBase', () => {
  let dialog: MatDialog;
  let formStatusSvc: FormStatusServiceMock;
  let cmService: CampaignModificationServiceMock;
  let mapperSvc: CampaignModificationMapperServiceMock;
  let undoSvc: MapperCampaignDataServiceMock;
  let route: ActivatedRoute;
  let datePipe: DatePipe;
  let auth: AuthServiceMock;

  let comp: TestSection;       // instancia con tabType != Notes
  let compNotes: TestSection;  // instancia con TabType.Notes

  beforeEach(() => {
    dialog = new DialogMock() as any;
    formStatusSvc = new FormStatusServiceMock();
    cmService = new CampaignModificationServiceMock();
    mapperSvc = new CampaignModificationMapperServiceMock() as any;
    undoSvc = new MapperCampaignDataServiceMock();
    route = new RouteMock() as any;
    datePipe = new DatePipe('es-ES');
    auth = new AuthServiceMock() as any;

    // tabType distinto a Notes (por si en tu enum solo tienes Notes, luego lo forzamos con un valor "custom")
    comp = new TestSection(
      dialog as any,
      formStatusSvc as any,
      cmService as any,
      mapperSvc as any,
      route,
      undoSvc as any,
      datePipe,
      (TabType as any).General ?? (999 as any), // fallback si no existe General
      auth as any
    );

    compNotes = new TestSection(
      dialog as any,
      formStatusSvc as any,
      cmService as any,
      mapperSvc as any,
      route,
      undoSvc as any,
      datePipe,
      TabType.Notes,
      auth as any
    );

    // FormGroup base para ambos
    const fg = new FormGroup({
      a: new FormControl('x'),
      b: new FormControl(1)
    });
    comp.parentForm = fg;
    compNotes.parentForm = new FormGroup({
      a: new FormControl('x'),
      b: new FormControl(1)
    });

    // Necesitamos que el "padre" tenga ciertos métodos/props: los espiaremos en la propia instancia
    spyOn<any>(comp, 'loadInitialInformation');
    spyOn<any>(compNotes, 'loadInitialInformation');

    // Simula suscripciones del padre
    (comp as any).sub2 = undefined;
    (comp as any).subLoadInfoTrigger = undefined;

    (compNotes as any).sub2 = undefined;
    (compNotes as any).subLoadInfoTrigger = undefined;
  });

  it('ngOnInit: se suscribe a statusChanges y loadInfoTrigger; actualiza parentValid y llama markDirty(true)', () => {
    const markDirtySpy = spyOn<any>(comp, 'markDirty').and.callThrough();

    comp.ngOnInit();

    // Disparamos un cambio de estado en el form
    comp.parentForm.get('a')?.setValue('y'); // dispara statusChanges
    expect(markDirtySpy).toHaveBeenCalledWith(true);
    expect((comp as any).parentValid).toBeTrue();

    // Disparamos el Subject de carga
    cmService.loadInfoTrigger.next();
    expect((comp as any).loadInitialInformation).toHaveBeenCalled();
  });

  it('ngOnDestroy: desuscribe las subs locales y del base', () => {
    comp.ngOnInit();
    // Forzamos subs de prueba
    const dummySub = cmService.loadInfoTrigger.subscribe();
    (comp as any).sub2 = dummySub;
    (comp as any).subLoadInfoTrigger = dummySub;

    spyOn(dummySub, 'unsubscribe').and.callThrough();

    comp.ngOnDestroy();

    expect(dummySub.unsubscribe).toHaveBeenCalledTimes(2);
  });

  it('unloadNotification: establece returnValue si el form está dirty', () => {
    const ev: any = { returnValue: undefined };
    comp.parentForm.markAsDirty();

    comp.unloadNotification(ev);

    expect(ev.returnValue).toBeTrue();
  });

  it('markDirty: marca dirty y notifica setFormStatuses(true) cuando markTouched=true', () => {
    comp.parentForm.markAsPristine();
    comp._markDirty(true);

    expect(comp.parentForm.dirty).toBeTrue();
    expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith((comp as any).tabType, true);
  });

  it('markPristine: marca pristine y notifica setFormStatuses(false) cuando markTouched=true', () => {
    comp.parentForm.markAsDirty();
    comp._markPristine(true);

    expect(comp.parentForm.pristine).toBeTrue();
    expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith((comp as any).tabType, false);
  });

  it('markAllAsTouched: marca touched todos los controles y listas auxiliares', () => {
    // Añadimos colecciones opcionales en el propio objeto
    (comp as any).unitOfMeasureControls = [new FormControl(), new FormControl()];
    (comp as any).listControls = [new FormControl()];
    (comp as any).listCommaControls = [new FormControl()];
    (comp as any).listTextWithMaster = [new FormControl()];
    (comp as any).maintenance = [new FormControl()];
    (comp as any).ca = [new FormControl()];
    (comp as any).options = [new FormControl()];
    (comp as any).bp = [new FormControl()];
    (comp as any).bp2 = [new FormControl()];

    // Aseguramos pristine/touched inicial
    Object.values(comp.parentForm.controls).forEach(c => c.markAsUntouched());

    comp._markAllAsTouched();

    // Controles del form
    expect(comp.parentForm.get('a')?.touched).toBeTrue();
    expect(comp.parentForm.get('b')?.touched).toBeTrue();

    // Colecciones auxiliares
    const collections: any[] = [
      ...(comp as any).unitOfMeasureControls,
      ...(comp as any).listControls,
      ...(comp as any).listCommaControls,
      ...(comp as any).listTextWithMaster,
      ...(comp as any).maintenance,
      ...(comp as any).ca,
      ...(comp as any).options,
      ...(comp as any).bp,
      ...(comp as any).bp2
    ];
    collections.forEach(c => expect(c.touched).toBeTrue());
  });

  it('onUndoChanges: si hay campaignDetailResolved, llama UndoSecondaryInfo, loadInitialInformation y markPristine(true)', () => {
    (comp as any).campaignDetailResolved = { id: 1 };
    const markPristineSpy = spyOn<any>(comp, 'markPristine').and.callThrough();

    comp._onUndoChanges();

    expect(undoSvc.UndoSecondaryInfo).toHaveBeenCalledWith((comp as any).campaignDetailResolved);
    expect((comp as any).loadInitialInformation).toHaveBeenCalled();
    expect(markPristineSpy).toHaveBeenCalledWith(true);
  });

  it('canDeactivate: con permisos y tabType=Notes devuelve true directamente', (done) => {
    compNotes.setCanModify(true);

    compNotes.canDeactivate().subscribe(v => {
      expect(v).toBeTrue();
      done();
    });
  });

  it('canDeactivate: con permisos y tabType!=Notes delega en canDeactivateBase(form.valid, form.enabled)', (done) => {
    comp.setCanModify(true);
    // Forzamos tabType no-Notes de forma segura
    (comp as any).tabType = 12345;

    const spyBase = spyOn<any>(comp, 'canDeactivateBase').and.returnValue(of(false));

    comp.canDeactivate().subscribe(v => {
      expect(spyBase).toHaveBeenCalledWith(true, true);
      expect(v).toBeFalse();
      done();
    });
  });

  it('canDeactivate: sin permisos devuelve true', (done) => {
    comp.setCanModify(false);

    comp.canDeactivate().subscribe(v => {
      expect(v).toBeTrue();
      done();
    });
  });

  it('checkManagementPolicy: sin permisos deshabilita el formulario', () => {
    expect(comp.parentForm.enabled).toBeTrue();

    comp.setCanModify(false);
    comp.callCheckManagementPolicy();

    expect(comp.parentForm.disabled).toBeTrue();
  });
});
