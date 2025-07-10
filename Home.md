import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ResultSpecialOffersWizardComponent } from './result-special-offers-wizard.component';
import { OfferModelApi } from '../special-offers-wizard';

describe('ResultSpecialOffersWizardComponent', () => {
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
        { provide: MatDialog, useValue: mockDialog },
        { provide: Router, useValue: mockRouter },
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
    }).compileComponents();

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
      financeMode: 'Cash',
      fuelTypes: 'Diesel',
      location: 'Madrid',
      make: 'Ford',
      maxPrice: 1500,
      minPrice: 800,
      model: 'Focus',
      texts: [],
      type: 0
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
