import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalService } from "@azure/msal-angular";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { CampaignModificationService } from 'src/app/campaign-modification/campaign-modification.service';
import { MarketPricingsService } from '../market-pricings.service';
import { ActivatedRoute } from '@angular/router';
import { ReactiveFormsModule } from '@angular/forms';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { MatRadioModule } from '@angular/material/radio';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { RouterTestingModule } from '@angular/router/testing';

describe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;
  let fakeCampaignMarketplaceDetailConfig: any;

  beforeEach(async () => {
    // Creamos un objeto fake para campaignMarketplaceDetailConfig.
    // Para que samePricesAsGlobals inicie en true, definimos las propiedades de "available" en false.
    fakeCampaignMarketplaceDetailConfig = {
      leaseAvailableChecked: false,
      loanAvailableChecked: false,
      saleAvailableChecked: false,
      leaseGlobalInfoChecked: false,
      saleGlobalInfoChecked: false,
      loanGlobalInfoChecked: false,
      thereIsLeaseGlobalInfo: true,
      thereIsSaleGlobalInfo: true,
      thereIsLoanGlobalInfo: true,
      // Métodos dummy (puedes usar spies para verificar llamadas)
      SetSalePrices: jasmine.createSpy('SetSalePrices'),
      CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
      SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
      CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
      SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
      CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
    };

    // Stub para MarketPricingsService que devuelva nuestro objeto fake
    const mockMarketPricingsService = {
      getMarkeplacePricesDetailConfig: (id: string) => fakeCampaignMarketplaceDetailConfig,
      setLeaseAvailableChecked: jasmine.createSpy('setLeaseAvailableChecked'),
      setLoanAvailableChecked: jasmine.createSpy('setLoanAvailableChecked'),
      setSaleAvailableChecked: jasmine.createSpy('setSaleAvailableChecked'),
      setLeaseGlobalInfoChecked: jasmine.createSpy('setLeaseGlobalInfoChecked'),
      setLoanGlobalInfoChecked: jasmine.createSpy('setLoanGlobalInfoChecked'),
      setSaleGlobalInfoChecked: jasmine.createSpy('setSaleGlobalInfoChecked')
    };

    // Stub para ActivatedRoute con la estructura que usa el componente
    const activatedRouteStub = {
      paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
      parent: {
        parent: {
          parent: {
            data: of({
              resolvedData: {
                campaignDetail: {
                  id: 1,
                  vat: 21,
                  currency: 'EUR',
                  pricings: [],
                  loanPrices: [],
                  salePrices: []
                },
                masterData: { Metadata: [] }
              }
            })
          }
        }
      }
    };

    // Stub para CampaignModificationService (si lo requiere el componente)
    const mockCampaignModificationService = jasmine.createSpyObj([
      'updatePricings',
      'deletePricings'
    ]);

    await TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent],
      imports: [
        MatDialogModule,
        MatRadioModule,
        ReactiveFormsModule,
        RouterTestingModule,
        BrowserAnimationsModule
      ],
      providers: [
        { provide: MarketPricingsService, useValue: mockMarketPricingsService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
        { provide: CampaignModificationService, useValue: mockCampaignModificationService },
        MsalService,
        {
          provide: MSAL_INSTANCE,
          useFactory: MSALInstanceFactory,
        },
        {
          provide: MSAL_GUARD_CONFIG,
          useFactory: MSALGuardConfigFactory,
        },
        {
          provide: MSAL_INTERCEPTOR_CONFIG,
          useFactory: MSALInterceptorConfigFactory,
        },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
        { provide: MatDialog, useValue: { open: () => ({ afterClosed: () => of(true) }) } }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;
    // Ejecutamos el ciclo de detección de cambios y ngOnInit para que se asigne campaignMarketplaceDetailConfig
    fixture.detectChanges();
    component.ngOnInit();
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
    expect(component.campaignMarketplaceDetailConfig).toBeTruthy();
  });

  it('should show the options (div with class "containerColumns") when clicking on radio button "customized"', fakeAsync(() => {
    // Con el stub, en ngOnInit se calcula:
    // samePricesAsGlobals = !false && !false && !false  => true
    expect(component.samePricesAsGlobals).toBeTrue();
    // Dado que samePricesAsGlobals es true, el contenido dependiente (por ejemplo, paneles de precios)
    // no se renderiza, pero los radio buttons sí aparecen (porque están dentro del *ngIf del campaignMarketplaceDetailConfig).
    const radioButtons = fixture.debugElement.queryAll(By.css('mat-radio-button'));
    expect(radioButtons.length).toBeGreaterThan(0);

    // A veces Angular Material asigna el valor a través de "ng-reflect-value".
    // Intentamos obtener el radio button "customized" usando ambos métodos.
    let customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );
    if (!customizedRadio) {
      customizedRadio = radioButtons.find(rb =>
        rb.attributes['ng-reflect-value'] === 'customized'
      );
    }
    expect(customizedRadio).toBeTruthy(); // Ahora debería existir

    // Simulamos el cambio: clic en el radio button "customized"
    customizedRadio.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    tick();
    fixture.detectChanges();

    // Luego de hacer click, se espera que samePricesAsGlobals pase a false
    expect(component.samePricesAsGlobals).toBeFalse();

    // Ahora se debe renderizar el contenedor (por ejemplo, un div con la clase "containerColumns")
    const containerColumns = fixture.debugElement.query(By.css('.containerColumns'));
    expect(containerColumns).toBeTruthy();

    // Como ejemplo, se verifica que dentro se renderice el panel de Lease Prices (un h3 que lo contenga)
    const leasePanel: HTMLElement = containerColumns.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();
    expect(leasePanel.textContent).toContain('Lease Prices');
  }));
});
