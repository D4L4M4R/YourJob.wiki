describe('CreateMasterDataComponent private actions', () => {
  let component: CreateMasterDataComponent;
  let fixture: ComponentFixture<CreateMasterDataComponent>;
  let service: jasmine.SpyObj<MasterDataManagementService>;
  let router: jasmine.SpyObj<Router>;
  let tenantsSubject: Subject<string[]>;

  beforeEach(() => {
    service = jasmine.createSpyObj('MasterDataManagementService', [
      'getMasterData',
      'createMasterData',
      'uploadFile',
      'reportRequested'
      // getTenants$ is an observable property – we will attach it below
    ]);

    service.getMasterData.and.returnValue(of([]));
    service.createMasterData.and.returnValue(of(void 0));
    service.uploadFile.and.returnValue(of(void 0));

    // Provide a controllable stream for getTenants$
    tenantsSubject = new Subject<string[]>();
    (service as any).getTenants$ = tenantsSubject.asObservable();

    router = jasmine.createSpyObj<Router>('Router', ['navigate']);

    ComponentTestBase.configureTestingModule(
      [CreateMasterDataComponent, MockAddTenantMasterDataComponent],
      [
        { provide: MasterDataManagementService, useValue: service },
        { provide: Router, useValue: router },
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              params: {},
              paramMap: {
                get: (key: string) => {
                  if (key === 'tenant') return 'New tenant with no fields'; // start with simple path
                  if (key === 'withValue') return 'false';
                  return null;
                }
              }
            }
          }
        }
      ]
    );

    fixture = TestBed.createComponent(CreateMasterDataComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();

    // Make form valid by default
    component.masterDataForm.get('tenantName')?.setValue('ES');
    const fields = component.masterDataFields;
    fields.clear();
    fields.push(component.buildFields('Brand', 'BMW', 'B M W'));
  });

  it('should upload master data and navigate when uploadMasterData is invoked', () => {
    const fakeFile = new File(['a,b,c'], 'data.csv', { type: 'text/csv' });
    // set the private field that method under test will read
    (component as any).fileToUpload = fakeFile;

    // avoid UI noise
    spyOn<any>(component, 'openDialog').and.stub();

    // call private method
    (component as any)['uploadMasterData']();

    // assert service call and navigation
    expect(service.uploadFile).toHaveBeenCalledWith('ES', fakeFile, false, undefined);
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/']);
  });

  it('should store file on handleFileInput and call uploadMasterData', () => {
    const file = new File(['x'], 'test.csv', { type: 'text/csv' });
    const event: any = { target: { files: [file] } };

    const spyUpload = spyOn<any>(component, 'uploadMasterData').and.stub();

    (component as any)['handleFileInput'](event);

    expect((component as any).fileToUpload).toBe(file);
    expect(spyUpload).toHaveBeenCalled();
  });

  it('should navigate back (and optionally show dialog) on deleteTenant', () => {
    spyOn<any>(component, 'openDialog').and.stub();

    (component as any)['deleteTenant']('ES');

    expect(router.navigate).toHaveBeenCalledWith(
      ['masterDataManagement/'],
      { queryParamsHandling: 'preserve' }
    );
    // If your private method shows a dialog, this will assert it:
    // expect((component as any).openDialog).toHaveBeenCalledWith('Tenant deleted');
  });

  it('should trigger reportRequested on onPerformSearch', () => {
    (component as any)['onPerformSearch']('Brand', 'ES', 'FR');

    // We only assert the trigger; the actual file/text is produced via service.report$
    expect(service.reportRequested).toHaveBeenCalledWith(component.masterDataForm, 'Brand');
  });

  it('should populate tenants list from getTenants$ on fillTenantsAdmin', () => {
    // ensure private target is present
    (component as any).tenantsAdmin = [];

    // call private method to attach subscription
    (component as any)['fillTenantsAdmin']();

    // simulate service emission
    tenantsSubject.next(['ES', 'FR']);

    expect((component as any).tenantsAdmin).toEqual(['ES', 'FR']);
  });
});
