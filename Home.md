import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CreateSpecialOffersWizardComponent } from './create-special-offers-wizard.component';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { ElementRef } from '@angular/core';
import { FormsModule } from '@angular/forms';

describe('CreateSpecialOffersWizardComponent', () => {
  let component: CreateSpecialOffersWizardComponent;
  let fixture: ComponentFixture<CreateSpecialOffersWizardComponent>;
  let routerSpy: jasmine.SpyObj<Router>;
  let dialogSpy: jasmine.SpyObj<MatDialog>;

  beforeEach(async () => {
    routerSpy = jasmine.createSpyObj('Router', ['navigate']);
    dialogSpy = jasmine.createSpyObj('MatDialog', ['open']);

    await TestBed.configureTestingModule({
      declarations: [CreateSpecialOffersWizardComponent],
      imports: [MatDialogModule, FormsModule],
      providers: [
        DatePipe,
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              data: of({
                resolvedData: {
                  allDataModel: {
                    specialOffersSearchVM: {
                      code: '123',
                      externalId: 'abc',
                      partner: 'partner1',
                      locale: 'ES',
                      channel: 'web'
                    },
                    offersCreateEmptyOffersVM: {}
                  }
                }
              })
            }
          }
        },
        { provide: Router, useValue: routerSpy },
        { provide: MatDialog, useValue: dialogSpy },
        MsalService,
        { provide: MSAL_INSTANCE, useFactory: MSALInstanceFactory },
        { provide: MSAL_GUARD_CONFIG, useFactory: MSALGuardConfigFactory },
        { provide: MSAL_INTERCEPTOR_CONFIG, useFactory: MSALInterceptorConfigFactory },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CreateSpecialOffersWizardComponent);
    component = fixture.componentInstance;

    // Simula campos de entrada para las ofertas
    component.CashOfferRangesInput = { nativeElement: { value: '1000,2000' } } as ElementRef;
    component.LeaseOfferRangesInput = { nativeElement: { value: '3000,4000' } } as ElementRef;
    component.LoanOfferRangesInput = { nativeElement: { value: '5000,6000' } } as ElementRef;

    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should open dialog if no offers are set on create', () => {
    component.allDataModel!.offersCreateEmptyOffersVM = {};
    component.onClickCreate();
    expect(dialogSpy.open).toHaveBeenCalled();
  });

  it('should navigate to /manage if offers are valid on create', () => {
    component.allDataModel!.offersCreateEmptyOffersVM = {
      leaseOffers: 1,
      leaseOfferRanges: '3000,4000',
      globalCulture: 'es-ES',
      leaseLabel: 'Oferta leasing',
      leaseDisclaimer: 'Condiciones leasing'
    };
    component.onClickCreate();
    expect(routerSpy.navigate).toHaveBeenCalledWith(['/specialOffersWizard/manage']);
  });

  it('should build lease offer in GetCreateViewModel', () => {
    const model = component.allDataModel!;
    model.offersCreateEmptyOffersVM = {
      leaseOffers: 1,
      leaseOfferRanges: '0,10000',
      globalCulture: 'es-ES',
      leaseLabel: 'Label',
      leaseDisclaimer: 'Disclaimer'
    };
    const result = component.GetCreateViewModel();
    expect(result.specialOffersFields.length).toBe(1);
    expect(result.specialOffersFields[0].financeMode).toBe('Lease');
  });

  it('should build cash offer in GetCreateViewModel', () => {
    const model = component.allDataModel!;
    model.offersCreateEmptyOffersVM = {
      cashOffers: 1,
      cashOfferRanges: '1000,2000',
      globalCulture: 'es-ES',
      cashLabel: 'Label',
      cashDisclaimer: 'Disclaimer'
    };
    const result = component.GetCreateViewModel();
    expect(result.specialOffersFields.length).toBe(1);
    expect(result.specialOffersFields[0].financeMode).toBe('Cash');
  });

  it('should build loan offer in GetCreateViewModel', () => {
    const model = component.allDataModel!;
    model.offersCreateEmptyOffersVM = {
      loanOffers: 1,
      loanOfferRanges: '1000,2000',
      globalCulture: 'es-ES',
      loanLabel: 'Label',
      loanDisclaimer: 'Disclaimer'
    };
    const result = component.GetCreateViewModel();
    expect(result.specialOffersFields.length).toBe(1);
    expect(result.specialOffersFields[0].financeMode).toBe('Loan');
  });
});
