describe('CreateMasterDataComponent behaviors', () => {
  let component: CreateMasterDataComponent;
  let fixture: ComponentFixture<CreateMasterDataComponent>;
  let svc: jasmine.SpyObj<MasterDataManagementService>;
  let router: jasmine.SpyObj<Router>;

  function setup(tenantParam: string | null, withValue = 'false', serviceReturn: any = of([])) {
    svc = jasmine.createSpyObj('MasterDataManagementService', ['getMasterData','createMasterData']);
    svc.getMasterData.and.returnValue(serviceReturn);
    svc.createMasterData.and.returnValue(of(void 0));

    router = jasmine.createSpyObj<Router>('Router', ['navigate']);

    ComponentTestBase.configureTestingModule(
      [CreateMasterDataComponent, MockAddTenantMasterDataComponent],
      [
        { provide: MasterDataManagementService, useValue: svc },
        { provide: Router, useValue: router },
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              params: { }, // fieldType/originTenant/destinationTenant no se usan aquí
              paramMap: {
                get: (key: string) => {
                  if (key === 'tenant') return tenantParam;
                  if (key === 'withValue') return withValue;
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
  }

  it('ngOnInit: "New tenant with no fields" pre-carga un único field y resetea el formulario', () => {
    setup('New tenant with no fields');
    // Debe haber un formArray con tantos grupos como tenantFields cargados (1)
    const arr = component.masterDataFields;
    expect(arr.length).toBe(1);
  });

  it('ngOnInit: "New tenant" pre-carga todos los FieldType (versión string del enum)', () => {
    setup('New tenant');
    const expectedCount = Object.values(FieldType).filter(v => isNaN(Number(v))).length;
    expect(component.masterDataFields.length).toBe(expectedCount);
  });

  it('ngOnInit: tenant existente (withValue=false) mapea campos y deja value vacío', () => {
    const apiList = [{ field: 'Brand', code: 'BMW', value: 'B M W' }];
    setup('ES', 'false', of(apiList as any));
    const arr = component.masterDataFields;
    expect(arr.length).toBe(1);
    const grp = arr.at(0) as FormGroup;
    expect(grp.get('field')?.value).toBe('Brand');
    expect(grp.get('code')?.value).toBe('BMW');
    expect(grp.get('value')?.value).toBe(''); // withValue=false
  });

  it('ngOnInit: tenant existente (withValue=true) conserva el value', () => {
    const apiList = [{ field: 'Brand', code: 'BMW', value: 'B M W' }];
    setup('ES', 'true', of(apiList as any));
    const grp = (component.masterDataFields.at(0) as FormGroup);
    expect(grp.get('value')?.value).toBe('B M W');
  });

  it('addField añade un FormGroup al FormArray', () => {
    setup('New tenant with no fields');
    const before = component.masterDataFields.length;
    component.addField();
    expect(component.masterDataFields.length).toBe(before + 1);
  });

  it('onFieldDeleted elimina el índice indicado del FormArray', () => {
    setup('New tenant with no fields');
    component.addField();
    component.addField();
    const before = component.masterDataFields.length;
    component.onFieldDeleted(1);
    expect(component.masterDataFields.length).toBe(before - 1);
  });

  it('buildFieldsForMasterData crea grupos con los valores proporcionados', () => {
    setup('New tenant with no fields');
    const input = [
      { field: 'Brand', code: 'BMW', value: 'B M W' },
      { field: 'Model', code: 'X3', value: 'x3' },
    ] as any;
    const groups = component.buildFieldsForMasterData(input);
    expect(groups.length).toBe(2);
    expect(groups[0].get('field')?.value).toBe('Brand');
    expect(groups[1].get('code')?.value).toBe('X3');
  });

  it('getFormGroup devuelve el mismo FormGroup', () => {
    setup('New tenant with no fields');
    const g = component.buildFields('Brand','BMW','');
    expect(component.getFormGroup(g)).toBe(g);
  });

  it('onSubmit válido: construye modelo, llama al servicio, dialog y navega', () => {
    setup('New tenant with no fields');
    spyOn<any>(component, 'openDialog').and.stub();

    component.masterDataForm.get('tenantName')?.setValue('ES');
    const arr = component.masterDataFields;
    arr.clear();
    arr.push(component.buildFields('Brand','BMW','B M W'));

    component.onSubmit();

    expect(svc.createMasterData).toHaveBeenCalled();
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/']);
  });

  it('onSubmit inválido: muestra diálogo de error y no llama servicio', () => {
    setup('New tenant with no fields');
    spyOn<any>(component, 'openDialog').and.stub();

    // tenantName requerido sin valor
    component.masterDataForm.get('tenantName')?.setValue('');

    component.onSubmit();

    expect(svc.createMasterData).not.toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('All parameters are required');
  });

  it('backToList navega preservando query params', () => {
    setup('New tenant');
    component.backToList();
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/'], { queryParamsHandling: 'preserve' });
  });

  it('ngOnDestroy desuscribe sub y createSub si existen', () => {
    setup('ES', 'false', of([]));
    // Forzamos suscripciones para simular que existen
    (component as any).sub = svc.getMasterData('ES','','').subscribe();
    (component as any).createSub = svc.createMasterData([] as any).subscribe();
    const s1 = (component as any).sub;
    const s2 = (component as any).createSub;
    spyOn(s1, 'unsubscribe').and.callThrough();
    spyOn(s2, 'unsubscribe').and.callThrough();

    component.ngOnDestroy();

    expect(s1.unsubscribe).toHaveBeenCalled();
    expect(s2.unsubscribe).toHaveBeenCalled();
  });

  it('ngOnInit: tenant existente y servicio devuelve EntityTrackerError → openDialog', () => {
    const err = new EntityTrackerError();
    err.friendlyMessage = 'Some error';
    setup('ES', 'false', of(err as any));
    const spyOpen = spyOn<any>(component, 'openDialog').and.stub();

    // ya se ejecutó en detectChanges() dentro de setup
    expect(spyOpen).toHaveBeenCalledWith('Some error');
  });
});
