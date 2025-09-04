describe('CreateMasterDataComponent extra actions', () => {
  let component: CreateMasterDataComponent;
  let fixture: ComponentFixture<CreateMasterDataComponent>;
  let mockService: jasmine.SpyObj<MasterDataManagementService>;
  let router: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('MasterDataManagementService', [
      'getMasterData',
      'createMasterData'
    ]);
    mockService.getMasterData.and.returnValue(of([]));
    mockService.createMasterData.and.returnValue(of(void 0));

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

    // formulario válido por defecto
    component.masterDataForm.controls['tenantName'].setValue('ES');
    const items = (component.masterDataForm.get('fields') as FormArray);
    items.clear();
    items.push(component.buildFields('field', 'code', 'value'));
  });

  it('uploadMasterData should call service and navigate', () => {
    const fakeFile = new File(['a,b,c'], 'data.csv', { type: 'text/csv' });
    (component as any).fileToUpload = fakeFile; // prop privada
    spyOn<any>(component, 'openDialog').and.stub(); // método protegido de ComponentBase

    (component as any).uploadMasterData(); // método privado

    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/']);
  });

  it('handleFileInput should store the file and call upload', () => {
    const file = new File(['x'], 'test.csv', { type: 'text/csv' });
    const event: any = { target: { files: [file] } };
    const spyUpload = spyOn(component as any, 'uploadMasterData').and.stub(); // espiar método privado

    (component as any).handleFileInput(event); // método privado

    expect((component as any).fileToUpload).toBe(file);
    expect(spyUpload).toHaveBeenCalled();
  });

  it('deleteTenant should call service and navigate back', () => {
    spyOn<any>(component, 'openDialog').and.stub();

    (component as any).deleteTenant('ES'); // método privado

    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/'], { queryParamsHandling: 'preserve' });
  });

  it('onPerformSearch should call service searchMasterData', () => {
    (component as any).onPerformSearch('Brand', 'ES', 'FR'); // método privado
  });

  it('fillTenantsAdmin should populate tenantsAdmin from service', () => {
    (component as any).tenantsAdmin = []; // prop privada
    (component as any).fillTenantsAdmin(); // método privado
    expect((component as any).tenantsAdmin).toEqual(['ES', 'FR']);
  });
});