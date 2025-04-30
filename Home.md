Si yo tengo esta clase base:


@Directive()
export abstract class CampaignModificationGlobalSectionBase extends ComponentBase {
  @ViewChildren(UnitOfMeasureComponent) unitOfMeasureControls: QueryList<UnitOfMeasureComponent> | undefined;
  @ViewChildren(ListControlComponent) listControls: QueryList<ListControlComponent> | undefined;
  @ViewChildren(ListCommaSeparatedControlComponent) listCommaControls: QueryList<ListCommaSeparatedControlComponent> | undefined;
  @ViewChildren(TextWithMasterComponentComponent) listTextWithMaster: QueryList<TextWithMasterComponentComponent> | undefined;
  @ViewChildren(MaintenanceInfoItemComponent) maintenance: QueryList<MaintenanceInfoItemComponent> | undefined;
  @ViewChildren(CustomAttributesItemComponent) ca: QueryList<CustomAttributesItemComponent> | undefined;
  @ViewChildren(BulletpointComponent) bp: QueryList<BulletpointComponent> | undefined;
  @ViewChildren(BulletpointsComponent) bp2: QueryList<BulletpointsComponent> | undefined;
  @ViewChildren(OptionItemComponent) options: QueryList<OptionItemComponent> | undefined;
  _formStatuses: Map<TabType, boolean> | undefined;
  campaignDetailResolved: CampaignDetailResolved | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  subFormStatuses: Subscription | undefined;
  subModify: Subscription | undefined;
  level: number;
  customAttributesKeys$!: Observable<string[] | undefined>;
  constructor(dialog: MatDialog,
    protected campaignModificationFormStatusService: CampaignModificationFormStatusService,
    protected campaignModificationService: CampaignModificationService,
    protected campaignModificationMapperService: CampaignModificationMapperService,
    private route: ActivatedRoute,
    private datePipe: DatePipe,
    protected tabType: TabType,
    level: number,
    private authService: AuthService,
    private breadcrumbService: BreadcrumbService) {
    super(dialog);
    this.level = level;
  }

la cual no tenía el parámetro private breadcrumbService: BreadcrumbService
Ese parámetro se lo añado.

Y otras clases que tiran de esa como:

@Directive()
export abstract class CampaignModificationSectionBase extends CampaignModificationGlobalSectionBase {
       
    parentForm!: FormGroup;
    protected parentValid : boolean = true;
    constructor(dialog: MatDialog,
        campaignModificationFormStatusService: CampaignModificationFormStatusService,
        campaignModificationService: CampaignModificationService,
        campaignModificationMapperService : CampaignModificationMapperService,
        route: ActivatedRoute,
        private undoService: MapperCampaignDataService,        
        datePipe: DatePipe,
        tabType: TabType,
        authService: AuthService,
        breadcrumbService: BreadcrumbService) {
        super(dialog,campaignModificationFormStatusService,campaignModificationService,campaignModificationMapperService,
          route,datePipe,tabType,2,authService, breadcrumbService);
    }

Me dicen este error:

super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, undoService, datePipe, TabType.Metadata, authService);
       ~~~~~

  src/app/campaign-modification/campaign-modification-sections/campaign-modification-section-base.ts:30:9
    30         breadcrumbService: BreadcrumbService) {
               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    An argument for 'breadcrumbService' was not provided.

Por qué?