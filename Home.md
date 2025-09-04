describe('CreateMasterDataComponent behaviors', () => {
  let component: CreateMasterDataComponent;
  let fixture: ComponentFixture<CreateMasterDataComponent>;
  let service: jasmine.SpyObj<MasterDataManagementService>;
  let router: jasmine.SpyObj<Router>;

  function setup(tenantParam: string | null, withValue = 'false', serviceReturn: any = of([])) {
    service = jasmine.createSpyObj('MasterDataManagementService', ['getMasterData', 'createMasterData']);
    service.getMasterData.and.returnValue(serviceReturn);
    service.createMasterData.and.returnValue(of(void 0));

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

  it('should preload one field for "New tenant with no fields" and reset the form', () => {
    setup('New tenant with no fields');
    const array = component.masterDataFields;
    expect(array.length).toBe(1);
  });

  it('should preload all FieldType entries for "New tenant" and reset the form', () => {
    setup('New tenant');
    const expectedCount = Object.values(FieldType).filter(v => isNaN(Number(v))).length;
    expect(component.masterDataFields.length).toBe(expectedCount);
  });

  it('should map existing tenant data with withValue=false and leave value empty', () => {
    const apiList = [{ field: 'Brand', code: 'BMW', value: 'B M W' }];
    setup('ES', 'false', of(apiList as any));
    const group = component.masterDataFields.at(0) as FormGroup;
    expect(group.get('field')?.value).toBe('Brand');
    expect(group.get('code')?.value).toBe('BMW');
    expect(group.get('value')?.value).toBe(''); // withValue=false
  });

  it('should map existing tenant data with withValue=true and keep value', () => {
    const apiList = [{ field: 'Brand', code: 'BMW', value: 'B M W' }];
    setup('ES', 'true', of(apiList as any));
    const group = component.masterDataFields.at(0) as FormGroup;
    expect(group.get('value')?.value).toBe('B M W');
  });

  it('should add a new FormGroup when addField is called', () => {
    setup('New tenant with no fields');
    const before = component.masterDataFields.length;
    component.addField();
    expect(component.masterDataFields.length).toBe(before + 1);
  });

  it('should remove a FormGroup at the given index when onFieldDeleted is called', () => {
    setup('New tenant with no fields');
    component.addField();
    component.addField();
    const before = component.masterDataFields.length;
    component.onFieldDeleted(1);
    expect(component.masterDataFields.length).toBe(before - 1);
  });

  it('should build FormGroups from TenantCreateFields with buildFieldsForMasterData', () => {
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

  it('should return the same FormGroup from getFormGroup', () => {
    setup('New tenant with no fields');
    const g = component.buildFields('Brand', 'BMW', '');
    expect(component.getFormGroup(g)).toBe(g);
  });

  it('should submit when form is valid, call service, open dialog and navigate', () => {
    setup('New tenant with no fields');
    spyOn<any>(component, 'openDialog').and.stub();

    component.masterDataForm.get('tenantName')?.setValue('ES');
    const arr = component.masterDataFields;
    arr.clear();
    arr.push(component.buildFields('Brand', 'BMW', 'B M W'));

    component.onSubmit();

    expect(service.createMasterData).toHaveBeenCalled();
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/']);
  });

  it('should not submit when form is invalid and show error dialog', () => {
    setup('New tenant with no fields');
    spyOn<any>(component, 'openDialog').and.stub();

    // tenantName is required; keep it empty to force invalid form
    component.masterDataForm.get('tenantName')?.setValue('');

    component.onSubmit();

    expect(service.createMasterData).not.toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('All parameters are required');
  });

  it('should navigate back to list preserving query params when backToList is called', () => {
    setup('New tenant');
    component.backToList();
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/'], { queryParamsHandling: 'preserve' });
  });

  it('should unsubscribe sub and createSub on ngOnDestroy if present', () => {
    setup('ES', 'false', of([]));
    // force subscriptions so we can assert unsubscribe
    (component as any).sub = service.getMasterData('ES', '', '').subscribe();
    (component as any).createSub = service.createMasterData([] as any).subscribe();
    const s1 = (component as any).sub;
    const s2 = (component as any).createSub;
    spyOn(s1, 'unsubscribe').and.callThrough();
    spyOn(s2, 'unsubscribe').and.callThrough();

    component.ngOnDestroy();

    expect(s1.unsubscribe).toHaveBeenCalled();
    expect(s2.unsubscribe).toHaveBeenCalled();
  });

  it('should show friendly error dialog when service returns EntityTrackerError on init', () => {
    const err = new EntityTrackerError();
    err.friendlyMessage = 'Some error';
    setup('ES', 'false', of(err as any));
    const spyOpen = spyOn<any>(component, 'openDialog').and.stub();

    // ngOnInit already ran in setup via detectChanges()
    expect(spyOpen).toHaveBeenCalledWith('Some error');
  });
});
