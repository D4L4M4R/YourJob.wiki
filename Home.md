beforeEach(() => {
  const dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);

  // ✅ servicio con ambos métodos
  formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>(
    'CampaignModificationFormStatusService',
    ['setFormStatuses', 'getAllFormStatuses']
  );
  formStatusSvc.getAllFormStatuses.and.returnValue(
    new Map<number, boolean>([[(TabType as any).General ?? 999, false], [TabType.Notes, false]])
  );

  cmService = { loadInfoTrigger: new Subject<void>() };
  mapperSvc = {};
  undoSvc = jasmine.createSpyObj('MapperCampaignDataService', ['UndoSecondaryInfo']);

  // ✅ ActivatedRoute con streams mockeados
  const route = {
    data: of({}),          // <- esto evita el error del subscribe()
    params: of({}),
    queryParams: of({}),
    fragment: of(null),
    url: of([]),
    snapshot: { data: {}, params: {}, queryParams: {} }
  } as unknown as ActivatedRoute;

  const datePipe = new DatePipe('es-ES');
  const auth = {} as any;

  comp = new TestSection(
    dialog as any, formStatusSvc as any, cmService as any, mapperSvc as any,
    route, undoSvc as any, datePipe, (TabType as any).General ?? 999, auth
  );
  compNotes = new TestSection(
    dialog as any, formStatusSvc as any, cmService as any, mapperSvc as any,
    route, undoSvc as any, datePipe, TabType.Notes, auth
  );

  comp.parentForm = new FormGroup({ a: new FormControl('x'), b: new FormControl(1) });
  compNotes.parentForm = new FormGroup({ a: new FormControl('x'), b: new FormControl(1) });

  spyOn<any>(comp, 'loadInitialInformation');     // stub -> no ejecuta tu throw
  spyOn<any>(compNotes, 'loadInitialInformation');
});
