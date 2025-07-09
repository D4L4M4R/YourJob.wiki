import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HttpTestingController, TestRequest, provideHttpClientTesting } from '@angular/common/http/testing';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { RouterTestingModule } from '@angular/router/testing';
import { environment } from 'src/environments/environment';
import { OwnersService } from './owners.service';
import { Owner } from './owner';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { of } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('Owner Service unit tests', () => {
  let service: OwnersService;
  let fixture: ComponentFixture<OwnersService>;
  let httpTestingController: HttpTestingController;
  let authMockService;
  let OWNERS = [
    {
      id: '1',
      countryCode: 'ES',
      countryModelName: 'SPAIN',
      locale: '',
      tenant: '',
      lightCancellation: false,
    },
    {
      id: '2',
      countryCode: 'FR',
      countryModelName: 'FRANCE',
      locale: '',
      tenant: '',
      lightCancellation: false,
    }
  ];
  let OWNERSAUTH = [
    {
      name: 'SPAIN',
      code: 'ES'
    },
    {
      name: 'FRANCE',
      code: 'FR'
    }
  ];

  beforeEach(async () => {
    authMockService = jasmine.createSpyObj(['getOwnersFilters', 'getCountriesFilters']);
    authMockService.getOwnersFilters.and.returnValue(OWNERSAUTH);
    authMockService.getCountriesFilters.and.returnValue([{ name: 'CountryA', code: 'CA' }]);
    await TestBed.configureTestingModule({
      imports: [MatDialogModule, FormsModule, RouterTestingModule],
      providers: [OwnersService,
        {
          provide: AuthService, useValue: authMockService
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
        }, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
    })
      .compileComponents();
    httpTestingController = TestBed.inject(HttpTestingController);
    service = TestBed.inject(OwnersService);
  });

  afterEach(async () => {
    httpTestingController.verify();
  });

  it('should return owners when get owners in service is used', () => {
    service.getOwners().subscribe({
      next: (data) => {
        expect((<Owner[]>data).length).toBe(OWNERSAUTH.length);
        expect((<Owner[]>data)[0].code).toBe(OWNERSAUTH[0].code);
        expect((<Owner[]>data)[0].name).toBe(OWNERSAUTH[0].name);
      }
    });
    let req: TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners`);
    expect(req.request.method).toEqual('GET');
    req.flush(OWNERS);
  });

  it('should return EntityTrackerError if api call fails', () => {
    service.getOwners().subscribe({
      next: () => fail('Expected error, but got data'),
      error: (error) => {
        expect((<EntityTrackerError>error).errorNumber).toBe(100);
      }
    });
    let req: TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners`);
    expect(req.request.method).toEqual('GET');
    req.flush('some error', { status: 500, statusText: 'Error' });
  });

  it('should return marketplaces when ownerChange is triggered', () => {
    service.marketplaces$.subscribe((marketplaces) => {
      expect(marketplaces.length).toBe(1);
      expect(marketplaces[0].name).toBe('Amazon');
    });

    service.onOwnerChange('testOwner');

    const req = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}MarketplaceDelegations?countrySource=testOwner`);
    expect(req.request.method).toBe('GET');
    req.flush([{ Id: 1, Name: 'Amazon', MarketplaceId: 99 }]);
  });

  it('should return countries when ownerChange is triggered', () => {
    service.countries$.subscribe((countries) => {
      expect(countries.length).toBe(1);
      expect(countries[0].code).toBe('CA');
    });

    service.onOwnerChange('testOwner');

    const req = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners/testOwner/Countries?countrySource=testOwner`);
    expect(req.request.method).toBe('GET');
    req.flush([{ Id: 1, Code: 'CA', Name: 'CountryA' }]);
  });

  it('should return brands when ownerChange is triggered', () => {
    service.brands$.subscribe((brands) => {
      expect(brands.length).toBe(1);
      expect(brands[0]).toBe('BrandA');
    });

    service.onOwnerChange('testOwner');

    const req = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Masters/testOwner?field=brand`);
    expect(req.request.method).toBe('GET');
    req.flush([{ value: 'BrandA' }]);
  });
});
