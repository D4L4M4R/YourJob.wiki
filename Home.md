import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';

import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalModule, MsalService } from "@azure/msal-angular";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { CampaignModificationService } from 'src/app/campaign-modification/campaign-modification.service';
import { ReactiveFormsModule, FormArray, FormGroup } from '@angular/forms';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { RouterTestingModule } from '@angular/router/testing';

fdescribe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let mockCampaignModificationService;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;

  beforeEach(async () => {
    mockCampaignModificationService = jasmine.createSpyObj([
      'updatePricings', 'deletePricings'
    ]);

    await TestBed.configureTestingModule({
      declarations: [MarketplacePricingsComponent],
      imports: [MatDialogModule, ReactiveFormsModule, RouterTestingModule
      ],
      providers: [
        { 
          provide: CampaignModificationService, 
          useValue: mockCampaignModificationService 
        },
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

    component.ngOnInit();
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should show the options (div with class "containerColumns") when click on radio button "customized"', () => {
    expect(component.samePricesAsGlobals).toBeTrue();
    expect(fixture.nativeElement.innerHTML).not.toContain('Lease Prices');

    const radioButtons = fixture.debugElement.queryAll(By.css('mat-radio-button'));
    const customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );
    expect(customizedRadio).toBeTruthy();

    customizedRadio?.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    fixture.detectChanges();

    expect(component.samePricesAsGlobals).toBeFalse();

    // With samePricesAsGlobals=false, div with *ngIf="!samePricesAsGlobals" must render.
    // It shows Lease Prices panel.
    const leasePanel: HTMLElement = fixture.nativeElement.querySelector('h3');
    expect(leasePanel).toBeTruthy();
    expect(leasePanel.textContent).toContain('Lease Prices');
  });
});
