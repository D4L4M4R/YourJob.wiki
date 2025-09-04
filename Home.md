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

  it('uploadMasterData should call service and navigate', () => {
    const fakeFile = new File(['a,b,c'], 'data.csv', { type: 'text/csv' });
    (component as any).fileToUpload = fakeFile;
    spyOn<any>(component, 'openDialog').and.stub();

    (component as any).uploadMasterData();

    expect(mockService.uploadMasterData).toHaveBeenCalledWith(fakeFile, 'ES');
    expect(router.navigate).toHaveBeenCalled();
  });

  it('handleFileInput should store the file and call upload', () => {
    const file = new File(['x'], 'test.csv', { type: 'text/csv' });
    const event: any = { target: { files: [file] } };
    const spyUpload = spyOn<any>(component, 'uploadMasterData').and.stub();

    (component as any).handleFileInput(event);

    expect((component as any).fileToUpload).toBe(file);
    expect(spyUpload).toHaveBeenCalled();
  });

  it('deleteTenant should call service and navigate back', () => {
    spyOn<any>(component, 'openDialog').and.stub();

    (component as any).deleteTenant('ES');

    expect(mockService.deleteTenant).toHaveBeenCalledWith('ES');
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/'], jasmine.any(Object));
  });

  it('onPerformSearch should call service searchMasterData', () => {
    (component as any).onPerformSearch('Brand', 'ES', 'FR');
    expect(mockService.searchMasterData).toHaveBeenCalledWith('Brand', 'ES', 'FR');
  });

  it('fillTenantsAdmin should populate tenantsAdmin from service', () => {
    (component as any).tenantsAdmin = [];
    (component as any).fillTenantsAdmin();
    expect(mockService.getTenantsAdmin).toHaveBeenCalled();
    expect((component as any).tenantsAdmin).toEqual(['ES', 'FR']);
  });
});
