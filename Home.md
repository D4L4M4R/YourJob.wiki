describe('CreateMasterDataComponent extra actions', () => {
  let component: CreateMasterDataComponent;
  let fixture: ComponentFixture<CreateMasterDataComponent>;
  let mockService: jasmine.SpyObj<MasterDataManagementService>;
  let router: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('MasterDataManagementService', [
      'getMasterData',
      'createMasterData',
      'uploadMasterData',
      'deleteTenant',
      'searchMasterData',
      'getTenantsAdmin'
    ]);
    mockService.getMasterData.and.returnValue(of([]));
    mockService.createMasterData.and.returnValue(of(void 0));
    mockService.uploadMasterData.and.returnValue(of({ ok: true }));
    mockService.deleteTenant.and.returnValue(of({ ok: true }));
    mockService.searchMasterData.and.returnValue(of([]));
    mockService.getTenantsAdmin.and.returnValue(of(['ES', 'FR']));

    router = jasmine.createSpyObj<Router>('Router', ['navigate', 'navigateByUrl']);

    ComponentTestBase.configureTestingModule(
      [CreateMasterDataComponent, MockAddTenantMasterDataComponent],
      [
        { provide: MasterDataManagementService, useValue: mockService },
        { provide: Router, useValue: router },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: { get: () => 'mock' },
            snapshot: {
              paramMap: {
                get: (key: string) => {
                  if (key === 'tenant') return 'ES';
                  if (key === 'withValue') return 'false';
                  return null;
                }
              },
              params: {}
            }
          }
        }
      ]
    );

    fixture = TestBed.createComponent(CreateMasterDataComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
    component.masterDataForm.controls['tenantName'].setValue('ES');
    const items = component.masterDataForm.get('fields') as FormArray;
    items.clear();
    items.push(component.buildFields('field', 'code', 'value'));
  });

  it('uploadMasterData should call service and navigat
