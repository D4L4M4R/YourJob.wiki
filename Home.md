// marketplace-pricings.component.spec.ts
import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { ReactiveFormsModule, FormArray, FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';

describe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ MarketplacePricingsComponent ],
      imports: [ ReactiveFormsModule ],
      providers: [
        // Se provee un stub para MatDialog (no se requiere funcionalidad real del diálogo)
        { provide: MatDialog, useValue: { open: () => ({ afterClosed: () => of(true) }) } }
      ]
    }).compileComponents();
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;

    // Creamos un objeto dummy para campaignMarketplaceDetailConfig
    component.campaignMarketplaceDetailConfig = {
      leaseAvailableChecked: true,
      loanAvailableChecked: true,
      saleAvailableChecked: true,
      leaseGlobalInfoChecked: false,
      saleGlobalInfoChecked: false,
      loanGlobalInfoChecked: false,
      thereIsLeaseGlobalInfo: true,
      thereIsSaleGlobalInfo: true,
      thereIsLoanGlobalInfo: true,
      // Métodos dummy (puedes usar spies para verificar si se llamaron)
      SetSalePrices: jasmine.createSpy('SetSalePrices'),
      CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
      SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
      CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
      SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
      CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
    };

    // Se invoca ngOnInit para inicializar el mainForm y demás propiedades
    component.ngOnInit();
    fixture.detectChanges();
  });

  it('debe mostrar el contenedor de precios (div con class "containerColumns") al hacer click en el radio button "customized"', () => {
    // Inicialmente, samePricesAsGlobals es true, por lo que el div *ngIf="!samePricesAsGlobals" NO se muestra.
    expect(component.samePricesAsGlobals).toBeTrue();
    // Para comprobarlo buscamos en el DOM un elemento que contenga “Lease Prices” (el título del panel de Lease)
    expect(fixture.nativeElement.innerHTML).not.toContain('Lease Prices');

    // Buscamos todos los radio buttons y seleccionamos el que tiene value "customized"
    const radioButtons = fixture.debugElement.queryAll(By.css('mat-radio-button'));
    const customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );
    expect(customizedRadio).toBeTruthy();

    // Simulamos el evento de cambio al hacer click en "customized"
    // (el objeto event simula un MatRadioChange con value "customized")
    customizedRadio.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    fixture.detectChanges();

    // Ahora samePricesAsGlobals debe ser false
    expect(component.samePricesAsGlobals).toBeFalse();

    // Con samePricesAsGlobals false, el div con *ngIf="!samePricesAsGlobals" se debe renderizar.
    // Por ejemplo, se muestra el panel de Lease Prices.
    const leasePanel: HTMLElement = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();
    expect(leasePanel.textContent).toContain('Lease Prices');
  });

  it('al hacer click en el radio button "globals" debe mostrarse el diálogo de confirmación y, al aceptarlo, ocultar el contenedor de precios, desactivar los checks y resetear los formularios', fakeAsync(() => {
    // Primero, simulamos que se ha personalizado (vista "customized")
    component.samePricesAsGlobals = false;

    // Agregamos datos dummy a los formularios para Lease, Loan y Sale
    const leaseArray = component.mainForm.get('lease') as FormArray;
    leaseArray.push(component.fb.group({ termInMonths: 12 }));
    const loanArray = component.mainForm.get('loan') as FormArray;
    loanArray.push(component.fb.group({ termInMonths: 24 }));
    const saleGroup = component.mainForm.get('sale') as FormGroup;
    saleGroup.patchValue({ pricingId: 1, price: 100, priceExcludingTaxes: 80, vat: component.vat });
    fixture.detectChanges();

    // Verificamos que el contenedor de precios se muestra (por ejemplo, que aparezca "Lease Prices")
    let leasePanel: HTMLElement = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();

    // Espiamos el método openGenericConfirmDialog para simular que el usuario acepta (devuelve true)
    spyOn(component, 'openGenericConfirmDialog').and.returnValue(of(true));

    // Buscamos el radio button con value "globals"
    const radioButtons = fixture.debugElement.queryAll(By.css('mat-radio-button'));
    const globalsRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'globals'
    );
    expect(globalsRadio).toBeTruthy();

    // Simulamos el evento de click sobre el radio button globals
    globalsRadio.triggerEventHandler('change', { value: 'globals', source: { checked: true } });
    // Usamos tick() para avanzar el observable del diálogo
    tick();
    fixture.detectChanges();

    // Ahora samePricesAsGlobals debe ser true (ya que se seleccionó globals)
    expect(component.samePricesAsGlobals).toBeTrue();

    // El contenedor de precios (div con *ngIf="!samePricesAsGlobals") ya no se muestra
    leasePanel = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeNull();

    // Se deben desactivar los checks: leaseAvailableChecked, loanAvailableChecked y saleAvailableChecked
    expect(component.campaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();

    // Además, se deben resetear (vaciar) los formularios:
    expect((component.mainForm.get('lease') as FormArray).length).toBe(0);
    expect((component.mainForm.get('loan') as FormArray).length).toBe(0);
    // Para el form de sale se espera que, tras resetear, los valores sean nulos
    expect((component.mainForm.get('sale') as FormGroup).value).toEqual({
      pricingId: null,
      price: null,
      priceExcludingTaxes: null,
      vat: null
    });
  }));
});
