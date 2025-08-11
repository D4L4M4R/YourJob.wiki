import { FormControl, FormGroup } from '@angular/forms';
import { of, Subject } from 'rxjs';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';

import { CampaignModificationSectionBase } from './campaign-modification-section-base';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';

// Minimal subclass to instantiate the abstract class
class TestSection extends CampaignModificationSectionBase {
  private _canModify = true;
  setCanModify(v: boolean) { this._canModify = v; }
  protected override hasModificationPermission(): boolean { return this._canModify; }

  public exposeCheckPolicy() { (this as any).checkManagementPolicy(); }
  public _markDirty(t: boolean){ (this as any).markDirty(t); }
  public _markPristine(t: boolean){ (this as any).markPristine(t); }
  public _markAllAsTouched(){ (this as any).markAllAsTouched(); }
  public _onUndoChanges(){ (this as any).onUndoChanges(); }
}

describe('CampaignModificationSectionBase', () => {
  let cmService: any;
  let formStatusSvc: any;
  let mapperSvc: any;
  let undoSvc: any;

  let comp: TestSection;
  let compNotes: TestSection;

  beforeEach(() => {
    const dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);
    formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>('FormStatus', ['setFormStatuses']);
    cmService = { loadInfoTrigger: new Subject<void>() };
    mapperSvc = {};
    undoSvc = jasmine.createSpyObj('MapperCampaignDataService', ['UndoSecondaryInfo']);
    const route = {} as ActivatedRoute;
    const datePipe = new DatePipe('es-ES');
    const auth = {} as any;

    comp = new TestSection(
      dialog as any,
      formStatusSvc as any,
      cmService as any,
      mapperSvc as any,
      route,
      undoSvc as any,
      datePipe,
      (TabType as any).General ?? 999,
      auth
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
      auth
    );

    comp.parentForm = new FormGroup({ a: new FormControl('x'), b: new FormControl(1) });
    compNotes.parentForm = new FormGroup({ a: new FormControl('x'), b: new FormControl(1) });

    spyOn<any>(comp, 'loadInitialInformation');
    spyOn<any>(compNotes, 'loadInitialInformation');
  });

  it('should subscribe to statusChanges and loadInfoTrigger in ngOnInit', () => {
    const md = spyOn<any>(comp, 'markDirty').and.callThrough();
    comp.ngOnInit();
    comp.parentForm.get('a')?.setValue('y');
    expect(md).toHaveBeenCalledWith(true);
    cmService.loadInfoTrigger.next();
    expect((comp as any).loadInitialInformation).toHaveBeenCalled();
  });

  it('should unsubscribe subscriptions in ngOnDestroy', () => {
    comp.ngOnInit();
    const s = cmService.loadInfoTrigger.subscribe();
    (comp as any).sub2 = s;
    (comp as any).subLoadInfoTrigger = s;
    spyOn(s, 'unsubscribe').and.callThrough();
    comp.ngOnDestroy();
    expect(s.unsubscribe).toHaveBeenCalledTimes(2);
  });

  it('should set returnValue in unloadNotification if form is dirty', () => {
    const ev: any = {};
    comp.parentForm.markAsDirty();
    comp.unloadNotification(ev);
    expect(ev.returnValue).toBeTrue();
  });

  it('should mark form dirty and notify service when markDirty(true)', () => {
    comp.parentForm.markAsPristine();
    comp._markDirty(true);
    expect(comp.parentForm.dirty).toBeTrue();
    expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith((comp as any).tabType, true);
  });

  it('should mark form pristine and notify service when markPristine(true)', () => {
    comp.parentForm.markAsDirty();
    comp._markPristine(true);
    expect(comp.parentForm.pristine).toBeTrue();
    expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith((comp as any).tabType, false);
  });

  it('should mark all controls as touched in markAllAsTouched', () => {
    (comp as any).unitOfMeasureControls = [new FormControl()];
    (comp as any).listControls = [new FormControl()];
    (comp as any).listCommaControls = [new FormControl()];
    (comp as any).listTextWithMaster = [new FormControl()];
    (comp as any).maintenance = [new FormControl()];
    (comp as any).ca = [new FormControl()];
    (comp as any).options = [new FormControl()];
    (comp as any).bp = [new FormControl()];
    (comp as any).bp2 = [new FormControl()];

    comp._markAllAsTouched();
    expect(comp.parentForm.get('a')?.touched).toBeTrue();
    expect((comp as any).unitOfMeasureControls[0].touched).toBeTrue();
  });

  it('should undo changes and mark form pristine in onUndoChanges', () => {
    (comp as any).campaignDetailResolved = { id: 1 };
    const mp = spyOn<any>(comp, 'markPristine').and.callThrough();
    comp._onUndoChanges();
    expect(undoSvc.UndoSecondaryInfo).toHaveBeenCalled();
    expect((comp as any).loadInitialInformation).toHaveBeenCalled();
    expect(mp).toHaveBeenCalledWith(true);
  });

  it('should return true in canDeactivate when tabType is Notes', (done) => {
    compNotes.setCanModify(true);
    compNotes.canDeactivate().subscribe(v => { expect(v).toBeTrue(); done(); });
  });

  it('should call canDeactivateBase when tabType is not Notes', (done) => {
    comp.setCanModify(true);
    (comp as any).tabType = 123;
    spyOn<any>(comp, 'canDeactivateBase').and.returnValue(of(false));
    comp.canDeactivate().subscribe(v => {
      expect((comp as any).canDeactivateBase).toHaveBeenCalledWith(true, true);
      expect(v).toBeFalse();
      done();
    });
  });

  it('should return true in canDeactivate when no modification permission', (done) => {
    comp.setCanModify(false);
    comp.canDeactivate().subscribe(v => { expect(v).toBeTrue(); done(); });
  });

  it('should disable form in checkManagementPolicy when no modification permission', () => {
    expect(comp.parentForm.enabled).toBeTrue();
    comp.setCanModify(false);
    comp.exposeCheckPolicy();
    expect(comp.parentForm.disabled).toBeTrue();
  });
});
