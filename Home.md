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
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { RouterTestingModule } from '@angular/router/testing';

describe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;
  let mockCampaignModificationService: any;
  let fakeCampaignMarketplaceDetailConfig: any;

  beforeEach(async () => {
    // Creamos un fake para campaignMarketplaceDetailConfig que se espera en el template.
    fakeCampaignMarketplaceDetailConfig = {
      leaseAvailableChecked: true,
      loanAvailableChecked: true,
      saleAvailableChecked: true,
      leaseGlobalInfoChecked: false,
      saleGlobalInfoChecked: false,
      loanGlobalInfoChecked: false,
      thereIsLeaseGlobalInfo: true,
      thereIsSaleGlobalInfo: true,
      thereIsLoanGlobalInfo: true,
      // Métodos dummy para la configuración
      SetSalePrices: jasmine.createSpy('SetSalePrices'),
      CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
      SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
      CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
      SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
      CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
    };

    // Stub para MarketPricingsService
    const mockMarketPricingsService = {
      getMarkeplacePricesDetailConfig: (id: string) => {
        return fakeCampaignMarketplaceDetailConfig;
      },
      // Otros métodos que use el componente pueden agregarse si es necesario
      setLeaseAvailableChecked: () => {},
      setLoanAvailableChecked: () => {},
      setSaleAvailableChecked: () => {},
      setLeaseGlobalInfoChecked: () => {},
      setLoanGlobalInfoChecked: () => {},
      setSaleGlobalInfoChecked: () => {}
    };

    // Stub para ActivatedRoute con la estructura necesaria.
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
                  pricings: [],       // Podrías poner datos dummy si los necesitas
                  loanPrices: [],
                  salePrices: []
                },
                masterData: {
                  Metadata: []      // O incluir datos dummy según tu lógica
                }
              }
            })
          }
        }
      }
    };

    mockCampaignModificationService = jasmine.createSpyObj([
      'updatePricings', 
      'deletePricings'
    ]);

    await TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent],
      imports: [
        MatDialogModule,
        MatRadioModule,
        ReactiveFormsModule,
        RouterTestingModule
      ],
      providers: [
        { provide: CampaignModificationService, useValue: mockCampaignModificationService },
        { provide: MarketPricingsService, useValue: mockMarketPricingsService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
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
    fixture.detectChanges(); // Se ejecuta el ciclo de detección de cambios

    // Llamamos a ngOnInit para inicializar el componente
    component.ngOnInit();
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should show the options (div with class "containerColumns") when click on radio button "customized"', () => {
    // Por defecto, después de initializeMarketplaceDetail(), la propiedad samePricesAsGlobals se calcula
    // Según nuestro stub: como fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked, etc. son true,
    // then samePricesAsGlobals = !true && !true && !true = false?  
    // Si deseas iniciar en modo globals, puedes modificar fakeCampaignMarketplaceDetailConfig.
    // Para este test, forzamos el estado inicial:
    component.samePricesAsGlobals = true;
    fixture.detectChanges();
    
    // Con samePricesAsGlobals true, el ng-container no se renderiza
    expect(fixture.nativeElement.innerHTML).not.toContain('Lease Prices');

    // Buscamos los radio buttons
    const radioButtons = fixture.debugElement.queryAll(By.css('mat-radio-button'));
    // Verificamos que se encontró el radio button con value "customized"
    const customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );
    expect(customizedRadio).toBeTruthy();

    // Simulamos el cambio: clic en "customized"
    customizedRadio.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    fixture.detectChanges();

    // Ahora se espera que samePricesAsGlobals sea false
    expect(component.samePricesAsGlobals).toBeFalse();

    // Y dado que campaignMarketplaceDetailConfig existe (viene de nuestro stub de MarketPricingsService),
    // el *ngIf del template se cumplirá y se renderizará el contenedor (por ejemplo, se muestra el panel de Lease Prices)
    const leasePanel: HTMLElement = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();
    expect(leasePanel.textContent).toContain('Lease Prices');
  });
});
