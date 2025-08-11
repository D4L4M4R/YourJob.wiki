beforeEach(() => {
  const dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);

  // ⬇️ Añadimos getAllFormStatuses
  formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>(
    'CampaignModificationFormStatusService',
    ['setFormStatuses', 'getAllFormStatuses']
  );
  // Devuelve un contenedor válido para el padre. Un Map vacío suele ser suficiente.
  formStatusSvc.getAllFormStatuses.and.returnValue(new Map());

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
