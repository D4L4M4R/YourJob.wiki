import { throwError, of, Subject } from 'rxjs';

describe('MasterDataManagementComponent targeted actions', () => {
  let component: MasterDataManagementComponent;
  let fixture: ComponentFixture<MasterDataManagementComponent>;
  let service: jasmine.SpyObj<MasterDataManagementService>;
  let ownersService: jasmine.SpyObj<OwnersService>;
  let mkService: jasmine.SpyObj<MarketplaceDelegationService>;
  let auth: jasmine.SpyObj<AuthService>;

  beforeEach(() => {
    service = jasmine.createSpyObj('MasterDataManagementService', [
      'getMastersList',
      'getTenantsChanged',
      'deleteMasterData',
      'uploadFile',
      'reportRequested'
    ]);
    ownersService = jasmine.createSpyObj('OwnersService', ['getOwners']);
    mkService = jasmine.createSpyObj('MarketplaceDelegationService', ['getMarketplaceDelegationsByOwner']);
    auth = jasmine.createSpyObj('AuthService', ['isAdmin', 'authorize']);
    auth.isAdmin.and.returnValue(true);

    // default stubs
    service.getMastersList.and.returnValue(of([]));
    service.deleteMasterData.and.returnValue(of(void 0));
    service.uploadFile.and.returnValue(of(void 0));
    // getTenants$ and report$ are observable properties; provide simple streams if needed
    (service as any).getTenants$ = of(['ES', 'FR']);
    (service as any).report$ = of('csv');

    ComponentTestBase.configureTestingModule(
      [MasterDataManagementComponent, MockMasterDataComponent],
      [
        { provide: MasterDataManagementService, useValue: service },
        { provide: OwnersService, useValue: ownersService },
        { provide: MarketplaceDelegationService, useValue: mkService },
        { provide: AuthService, useValue: auth },
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: { queryParams: {} },
            paramMap: of({ get: () => null })
          }
        }
      ]
    );

    fixture = TestBed.createComponent(MasterDataManagementComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();

    // Make the search form valid by default
    component.masterDataManagementForm.get('fieldType')?.setValue('Brand');
    component.masterDataManagementForm.get('originTenant')?.setValue('ES');
    component.masterDataManagementForm.get('destinationTenant')?.setValue('FR');
  });

  // ---------- uploadMasterData ----------
  it('should upload master data and close modal + show success dialog', () => {
    // Arrange
    component.uploadTenant = 'ES';
    const fakeFile = new File(['a,b,c'], 'data.csv', { type: 'text/csv' });
    component.uploadFile = fakeFile;

    const clickSpy = jasmine.createSpy('click');
    (component as any).closeModalUpload = { nativeElement: { click: clickSpy } };

    spyOn<any>(component, 'openDialog').and.stub();
    service.uploadFile.and.returnValue(of(void 0));

    // Act
    component.uploadMasterData();

    // Assert
    expect(service.uploadFile).toHaveBeenCalledWith('ES', fakeFile, false, undefined);
    expect(clickSpy).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Uploaded ok');
  });

  it('should show error dialog and close modal when upload fails', () => {
    // Arrange
    component.uploadTenant = 'ES';
    const fakeFile = new File(['x'], 'bad.csv');
    component.uploadFile = fakeFile;

    const clickSpy = jasmine.createSpy('click');
    (component as any).closeModalUpload = { nativeElement: { click: clickSpy } };

    spyOn<any>(component, 'openDialog').and.stub();
    service.uploadFile.and.returnValue(throwError(() => ({ friendlyMessage: 'Boom' })));

    // Act
    component.uploadMasterData();

    // Assert
    expect(clickSpy).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Boom');
  });

  // ---------- handleFileInput ----------
  it('should store the selected file when handleFileInput is called', () => {
    const f = new File(['data'], 'file.csv', { type: 'text/csv' });
    const event: any = { currentTarget: { files: [f] } };

    component.handleFileInput(event as Event);

    expect(component.uploadFile).toBe(f);
  });

  // ---------- deleteTenant ----------
  it('should delete tenant, close modal, show success dialog, and refresh list', () => {
    // Arrange
    component.deleteTenantModel.tenant = 'ES';
    const clickSpy = jasmine.createSpy('click');
    (component as any).closeModalDelete = { nativeElement: { click: clickSpy } };

    spyOn<any>(component, 'openDialog').and.stub();
    const refreshSpy = spyOn(component, 'subscribeToSearch').and.stub();
    service.deleteMasterData.and.returnValue(of(void 0));

    // Act
    component.deleteTenant();

    // Assert
    expect(service.deleteMasterData).toHaveBeenCalledWith(component.deleteTenantModel);
    expect(clickSpy).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Deleted ok');
    expect(refreshSpy).toHaveBeenCalled();
  });

  it('should show error dialog and close modal when deleteTenant fails', () => {
    component.deleteTenantModel.tenant = 'ES';
    const clickSpy = jasmine.createSpy('click');
    (component as any).closeModalDelete = { nativeElement: { click: clickSpy } };

    spyOn<any>(component, 'openDialog').and.stub();
    service.deleteMasterData.and.returnValue(throwError(() => ({ friendlyMessage: 'Nope' })));

    component.deleteTenant();

    expect(clickSpy).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Nope');
  });

  // ---------- onPerformSearch ----------
  it('should mark form as pristine and perform search when form is valid', () => {
    const sSpy = spyOn(component, 'subscribeToSearch').and.stub();
    component.masterDataManagementForm.markAsDirty();

    component.onPerformSearch();

    expect(sSpy).toHaveBeenCalled();
    expect(component.masterDataManagementForm.pristine).toBeTrue();
  });

  it('should not perform search when form is invalid', () => {
    const sSpy = spyOn(component, 'subscribeToSearch').and.stub();
    component.masterDataManagementForm.get('fieldType')?.setValue('');
    expect(component.masterDataManagementForm.valid).toBeFalse();

    component.onPerformSearch();

    expect(sSpy).not.toHaveBeenCalled();
  });

  // ---------- fillTenantsAdmin (private) ----------
  it('should sort and populate origin/destination tenants in fillTenantsAdmin (private)', () => {
    // Call private method via "as any"
    (component as any).fillTenantsAdmin(['b', 'A', 'c']);

    // Expect both lists filled and sorted (case-insensitive)
    expect(component.originTenants.length).toBe(3);
    expect(component.destinationTenants.length).toBe(3);

    const originCodes = component.originTenants.map(t => (t as any).code ?? (t as any).value ?? (t as any).text);
    const destCodes = component.destinationTenants.map(t => (t as any).code ?? (t as any).value ?? (t as any).text);

    expect(originCodes).toEqual(['A', 'b', 'c']);
    expect(destCodes).toEqual(['A', 'b', 'c']);
  });
});
