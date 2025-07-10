Vale, el test me ha quedado así:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CreateSpecialOffersWizardComponent } from './create-special-offers-wizard.component';
import { ElementRef } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { OffersCreateEmptyOffersVM } from '../special-offers-wizard';

fdescribe('CreateSpecialOffersWizardComponent', () => {
  let component: CreateSpecialOffersWizardComponent;
  let fixture: ComponentFixture<CreateSpecialOffersWizardComponent>;
  let routerSpy: jasmine.SpyObj<Router>;
  let dialogSpy: jasmine.SpyObj<MatDialog>;

  beforeEach(async () => {
    routerSpy = jasmine.createSpyObj('Router', ['navigate']);
    dialogSpy = jasmine.createSpyObj('MatDialog', ['open']);

    await TestBed.configureTestingModule({
      declarations: [CreateSpecialOffersWizardComponent],
      providers: [
        DatePipe,
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({
                resolvedData:
                {
                  allDataModel: {
                    specialOffersSearchVM: {
                      code: '123',
                      externalId: 'abc',
                      partner: 'partner1',
                      locale: 'ES',
                      channel: 'web'
                    },
                    offersCreateEmptyOffersVM: {},
                    error: null
                  }
                }
              })
            }
          }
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
      ]
    })
      .compileComponents();

    fixture = TestBed.createComponent(CreateSpecialOffersWizardComponent);
    component = fixture.componentInstance;

    component.CashOfferRangesInput = { nativeElement: { value: '1000,2000' } } as ElementRef;
    component.LeaseOfferRangesInput = { nativeElement: { value: '3000,4000' } } as ElementRef;
    component.LoanOfferRangesInput = { nativeElement: { value: '5000,6000' } } as ElementRef;

    fixture.detectChanges();
  });

  function getOffersCreateEmptyOffersVM(): OffersCreateEmptyOffersVM {
    return {
      leaseOffers: undefined,
      leaseOfferRanges: undefined,
      globalCulture: undefined,
      leaseLabel: undefined,
      leaseDisclaimer: undefined,
      cashOffers: undefined,
      loanOffers: undefined,
      cashOfferRanges: undefined,
      loanOfferRanges: undefined,
      cashLabel: undefined,
      loanLabel: undefined,
      cashDisclaimer: undefined,
      loanDisclaimer: undefined,
      specialOfferCode: undefined,
      externalId: undefined,
      partner: undefined,
      country: undefined,
      channel: undefined,
      startDate: undefined,
      endDate: undefined,
      specialOffersFields: [],
      error: undefined,
    };
  }

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should open dialog if no offers are set on create', () => {
    let offersCreateEmptyOffersVM = getOffersCreateEmptyOffersVM();

    component.allDataModel!.offersCreateEmptyOffersVM = offersCreateEmptyOffersVM;
    component.onClickCreate();
    expect(dialogSpy.open).toHaveBeenCalled();
  });

  it('should navigate to /manage if offers are valid on create', () => {
    let offersCreateEmptyOffersVM = getOffersCreateEmptyOffersVM();

    offersCreateEmptyOffersVM.leaseOffers = 1;
    offersCreateEmptyOffersVM.leaseOfferRanges = '3000,4000';
    offersCreateEmptyOffersVM.globalCulture = 'es-ES';
    offersCreateEmptyOffersVM.leaseLabel = 'Offer leasing';
    offersCreateEmptyOffersVM.leaseDisclaimer = 'Condiciones leasing';

    component.allDataModel!.offersCreateEmptyOffersVM = offersCreateEmptyOffersVM;
    component.onClickCreate();
    expect(routerSpy.navigate).toHaveBeenCalledWith(['/specialOffersWizard/manage']);
  });

  it('should build lease offer in GetCreateViewModel', () => {
    const model = component.allDataModel!;

    let offersCreateEmptyOffersVM = getOffersCreateEmptyOffersVM();

    offersCreateEmptyOffersVM.leaseOffers = 1;
    offersCreateEmptyOffersVM.leaseOfferRanges = '0,10000';
    offersCreateEmptyOffersVM.globalCulture = 'es-ES';
    offersCreateEmptyOffersVM.leaseLabel = 'Label';
    offersCreateEmptyOffersVM.leaseDisclaimer = 'Disclaimer';

    model.offersCreateEmptyOffersVM = offersCreateEmptyOffersVM;

    const result = component.GetCreateViewModel();
    expect(result.specialOffersFields.length).toBe(1);
    expect(result.specialOffersFields[0].financeMode).toBe('Lease');
  });

  it('should build cash offer in GetCreateViewModel', () => {
    const model = component.allDataModel!;

    let offersCreateEmptyOffersVM = getOffersCreateEmptyOffersVM();

    offersCreateEmptyOffersVM.cashOffers = 1;
    offersCreateEmptyOffersVM.cashOfferRanges = '1000,2000';
    offersCreateEmptyOffersVM.globalCulture = 'es-ES';
    offersCreateEmptyOffersVM.cashLabel = 'Label';
    offersCreateEmptyOffersVM.cashDisclaimer = 'Disclaimer';

    model.offersCreateEmptyOffersVM = offersCreateEmptyOffersVM;

    const result = component.GetCreateViewModel();
    expect(result.specialOffersFields.length).toBe(1);
    expect(result.specialOffersFields[0].financeMode).toBe('Cash');
  });

  it('should build loan offer in GetCreateViewModel', () => {
    const model = component.allDataModel!;

    let offersCreateEmptyOffersVM = getOffersCreateEmptyOffersVM();

    offersCreateEmptyOffersVM.loanOffers = 1;
    offersCreateEmptyOffersVM.loanOfferRanges = '1000,2000';
    offersCreateEmptyOffersVM.globalCulture = 'es-ES';
    offersCreateEmptyOffersVM.loanLabel = 'Label';
    offersCreateEmptyOffersVM.loanDisclaimer = 'Disclaimer';

    model.offersCreateEmptyOffersVM = offersCreateEmptyOffersVM;

    const result = component.GetCreateViewModel();
    expect(result.specialOffersFields.length).toBe(1);
    expect(result.specialOffersFields[0].financeMode).toBe('Loan');
  });
});

Pero tengo estos errores:

[CreateSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=CreateSpecialOffersWizardComponent) > [should navigate to /manage if offers are valid on create](http://localhost:9876/context.html?spec=CreateSpecialOffersWizardComponent%20should%20navigate%20to%20%2Fmanage%20if%20offers%20are%20valid%20on%20create)
Expected spy Router.navigate to have been called with:
  [ [ '/specialOffersWizard/manage' ] ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/2-create-special-offers-wizard/create-special-offers-wizard.component.spec.ts:131:32)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[CreateSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=CreateSpecialOffersWizardComponent) > [should open dialog if no offers are set on create](http://localhost:9876/context.html?spec=CreateSpecialOffersWizardComponent%20should%20open%20dialog%20if%20no%20offers%20are%20set%20on%20create)
Expected spy MatDialog.open to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/2-create-special-offers-wizard/create-special-offers-wizard.component.spec.ts:117:28)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
