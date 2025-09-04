import { ComponentFixture, TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { CreateMasterDataComponent } from './create-masterData.component';
import { MasterDataManagementService } from './masterData-management.service';
import { ComponentTestBase } from 'src/app/testing/componentTestBase';
import { MockAddTenantMasterDataComponent } from 'src/app/testing/mockComponents';
import { ActivatedRoute, Router } from '@angular/router';
import { FormArray } from '@angular/forms';

describe('CreateMasterDataComponent extra actions', () => {
  let component: CreateMasterDataComponent;
  let fixture: ComponentFixture<CreateMasterDataComponent>;
  let mockService: jasmine.SpyObj<MasterDataManagementService>;
  let router: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('MasterDataManagementService', [
      'getMasterData',
      'createMasterData',
      // 👇 nuevos métodos que vamos a testear
      'uploadMasterData',
      'deleteTenant',
      'searchMasterData',
      'getTenantsAdmin'
    ]);

    // defaults seguros
    mockService.getMasterData.and.returnValue(of([]));
    mockService.createMasterData.and.returnValue(of(void 0));
    mockService.uploadMasterData.and.returnValue(of({ ok: true }));
    mockService.deleteTenant.and.returnValue(of({ ok: true }));
    mockService.searchMasterData.and.returnValue(of([]));
    mockService.getTenantsAdmin.and.returnValue(of(['ES', 'FR']));

    router = jasmine.createSpyObj<Router>('Router', ['navigate', 'navigateByUrl']);

    ComponentTestBase.configureTestingModule(
      // Declarations
      [CreateMasterDataComponent, MockAddTenantMasterDataComponent],
      // Providers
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
                  // simulamos "tenant" existente por defecto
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

    // Prepara un formulario válido por defecto
    fixture.detectChanges();
    component.masterDataForm.controls['tenantName'].setValue('ES');
    const items = component.masterDataForm.get('fields') as FormArray;
    items.clear();
    items.push(component.buildFields('field', 'code', 'value'));
  });

  it('uploadMasterData: should call service with selected file and tenant, then navigate', () => {
    // Supuesto: el componente guarda el archivo en una propiedad (ajusta el nombre si difiere)
    // e.g. this.fileToUpload o this.selectedFile
    const fakeFile = new File(['a,b,c'], 'data.csv', { type: 'text/csv' });
    (component as any).fileToUpload = fakeFile; // <-- ajusta si tu prop se llama distinto

    // evitamos UI: espiamos openDialog si tu ComponentBase lo muestra
    spyOn<any>(component, 'openDialog').and.stub();

    // Llamada
    (component as any).uploadMasterData();

    expect(mockService.uploadMasterData).toHaveBeenCalledWith(fakeFile, 'ES'); // ajusta firma si difiere
    expect(router.navigate).toHaveBeenCalled(); // por ejemplo, a 'masterDataManagement/'
  });

  it('handleFileInput: should store the file and optionally trigger upload', () => {
    const blob = new Blob(['x,y,z'], { type: 'text/csv' });
    const file = new File([blob], 'test.csv', { type: 'text/csv' });

    // Prepara el evento simulado de <input type="file">
    const event: any = { target: { files: [file] } };

    // Si tu handleFileInput llama internamente a uploadMasterData, deja esta expectativa activa.
    // Si NO lo hace automáticamente, comenta la siguiente línea.
    const spyUpload = spyOn<any>(component, 'uploadMasterData').and.callThrough();

    (component as any).handleFileInput(event);

    // la propiedad que uses para guardar el archivo (ajusta el nombre si difiere)
    expect((component as any).fileToUpload).toBe(file);
    expect(spyUpload).toHaveBeenCalled(); // comenta si no autollama
  });

  it('deleteTenant: should call service and navigate back to list', () => {
    spyOn<any>(component, 'openDialog').and.stub();

    (component as any).deleteTenant('ES'); // si tu método lee del form, también valdría sin argumento

    expect(mockService.deleteTenant).toHaveBeenCalledWith('ES'); // ajusta firma si difiere
    expect(router.navigate).toHaveBeenCalledWith(['masterDataManagement/'], { queryParamsHandling: 'preserve' } as any);
  });

  it('onPerformSearch: should call service or navigate with filters', () => {
    // Dos patrones posibles:
    //  1) llama a un servicio searchMasterData(...)
    //  2) navega con query params

    // Simula filtros; ajusta nombres si tu método los toma del formulario/inputs
    const filters = { fieldType: 'Brand', originTenant: 'ES', destinationTenant: 'FR' };
    (component as any).onPerformSearch(filters.fieldType, filters.originTenant, filters.destinationTenant);

    // Si tu implementación llama servicio:
    expect(mockService.searchMasterData).toHaveBeenCalledWith(filters.fieldType, filters.originTenant, filters.destinationTenant);

    // Si además navega:
    // expect(router.navigate).toHaveBeenCalledWith(jasmine.any(Array), jasmine.objectContaining({
    //   queryParams: filters
    // }));
  });

  it('fillTenantsAdmin: should populate internal list with service result', () => {
    // Supuesto: el componente guarda una lista tipo tenantsAdmin / tenants
    (component as any).tenantsAdmin = [];

    (component as any).fillTenantsAdmin();

    expect(mockService.getTenantsAdmin).toHaveBeenCalled();
    expect((component as any).tenantsAdmin).toEqual(['ES', 'FR']);
  });
});
