Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ResultSpecialOffersWizardComponent } from './result-special-offers-wizard.component';
import { MatDialog } from '@angular/material/dialog';
import { OfferModelApi } from '../special-offers-wizard';
import { FinanceModesSpecialOffers } from 'src/app/enums/enumFinanceModesSpecialOffers';
import { OfferType } from 'src/app/enums/enumOfferType';

fdescribe('ResultSpecialOffersWizardComponent', () => {
  let component: ResultSpecialOffersWizardComponent;
  let fixture: ComponentFixture<ResultSpecialOffersWizardComponent>;
  let mockDialog: jasmine.SpyObj<MatDialog>;
  let mockRouter: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);

    await TestBed.configureTestingModule({
      declarations: [ResultSpecialOffersWizardComponent],
      providers: [
        DatePipe,
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({ resolvedData: { allDataModel: {}, error: null } })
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

    fixture = TestBed.createComponent(ResultSpecialOffersWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should open dialog with offer data', () => {
    const offer: OfferModelApi = {
      amount: 1000,
      financeMode: FinanceModesSpecialOffers.Cash,
      fuelTypes: 'Diesel',
      location: 'Madrid',
      make: 'Ford',
      maxPrice: 1500,
      minPrice: 800,
      model: 'Focus',
      texts: [],
      type: OfferType.FixedAmount
    };

    component.openTextPopUp(offer);

    expect(mockDialog.open).toHaveBeenCalled();
    expect(mockDialog.open).toHaveBeenCalledWith(jasmine.any(Function), {
      data: offer
    });
  });

  it('should navigate back to manage page if externalId is undefined', () => {
    component.allDataModel = {
      offersCreateEmptyOffersVM: {},
      offersCreateViewModel: { specialOfferCode: 'code' }
    } as any;

    component.onClickBack();

    expect(mockRouter.navigate).toHaveBeenCalledWith(['/specialOffersWizard/manage/']);
  });

  it('should navigate back to create page if externalId is defined', () => {
    component.allDataModel = {
      offersCreateEmptyOffersVM: { externalId: 'EXT123' },
      offersCreateViewModel: { specialOfferCode: 'code' }
    } as any;

    component.onClickBack();

    expect(mockRouter.navigate).toHaveBeenCalledWith(['/specialOffersWizard/create/']);
  });
});


Y me da estos errores:

[ResultSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=ResultSpecialOffersWizardComponent) > [should navigate back to create page if externalId is defined](http://localhost:9876/context.html?spec=ResultSpecialOffersWizardComponent%20should%20navigate%20back%20to%20create%20page%20if%20externalId%20is%20defined)
Expected spy Router.navigate to have been called with:
  [ [ '/specialOffersWizard/create/' ] ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/4-result-special-offers-wizard/result-special-offers-wizard.component.spec.ts:107:33)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[ResultSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=ResultSpecialOffersWizardComponent) > [should navigate back to manage page if externalId is undefined](http://localhost:9876/context.html?spec=ResultSpecialOffersWizardComponent%20should%20navigate%20back%20to%20manage%20page%20if%20externalId%20is%20undefined)
Expected spy Router.navigate to have been called with:
  [ [ '/specialOffersWizard/manage/' ] ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/4-result-special-offers-wizard/result-special-offers-wizard.component.spec.ts:96:33)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[ResultSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=ResultSpecialOffersWizardComponent) > [should open dialog with offer data](http://localhost:9876/context.html?spec=ResultSpecialOffersWizardComponent%20should%20open%20dialog%20with%20offer%20data)
Expected spy MatDialog.open to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/4-result-special-offers-wizard/result-special-offers-wizard.component.spec.ts:82:29)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy MatDialog.open to have been called with:
  [ <jasmine.any(Function)>, Object({ data: Object({ amount: 1000, financeMode: 'cash', fuelTypes: 'Diesel', location: 'Madrid', make: 'Ford', maxPrice: 1500, minPrice: 800, model: 'Focus', texts: [  ], type: 'FixedAmount' }) }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/4-result-special-offers-wizard/result-special-offers-wizard.component.spec.ts:83:29)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)