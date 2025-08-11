beforeEach(() => {
  const dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);

  // ✅ solo una creación del spy, con ambos métodos
  formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>(
    'CampaignModificationFormStatusService',
    ['setFormStatuses', 'getAllFormStatuses']
  );

  // ✅ devuelve un Map con claves esperadas por la base
  const statuses = new Map<number, boolean>([
    [(TabType as any).General ?? 999, false],
    [TabType.Notes, false],
  ]);
  formStatusSvc.getAllFormStatuses.and.returnValue(statuses);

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


class TestSection extends CampaignModificationSectionBase {
  protected override initForm(): void { /* no-op for tests */ }
  protected override onSubmit(): boolean { return true; }
  protected override loadInitialInformation(): void { /* no-op; spied later */ }

  private _canModify = true;
  setCanModify(v: boolean) { this._canModify = v; }
  protected override hasModificationPermission(): boolean { return this._canModify; }

  public exposeCheckPolicy() { (this as any).checkManagementPolicy(); }
  public _markDirty(t: boolean) { (this as any).markDirty(t); }
  public _markPristine(t: boolean) { (this as any).markPristine(t); }
  public _markAllAsTouched() { (this as any).markAllAsTouched(); }
  public _onUndoChanges() { (this as any).onUndoChanges(); }
}
