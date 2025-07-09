De este servicio:

import { HttpClient, HttpContext, HttpErrorResponse, HttpParams } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Country, Marketplace, Owner, OwnerQueryProcessed } from './owner';
import { OwnerModel } from 'src/app/model/ownerModel';
import { BehaviorSubject, Observable, Subject, catchError, delay, map, of, pipe, switchMap, tap, throwError } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MarketplaceModel } from 'src/app/model/marketplaceModel';
import { CACHEABLE } from 'src/app/core/cache.interceptor';
import { CountryModel } from 'src/app/model/countryModel';
import { AuthService } from 'src/app/core/auth.service';
import { OmegaServiceBase } from 'src/app/core/omegaServiceBase.service';
import { ParamMap } from '@angular/router';
import { MasterDataTenantModel } from 'src/app/masterData/masterData';
import { environment } from 'src/environments/environment';
import { MatDialog } from '@angular/material/dialog';




@Injectable({
  providedIn: 'root'
})
export class OwnersService extends OmegaServiceBase {

  constructor(private http: HttpClient, private authService: AuthService){
    super();
  }
  //To manage when the query parameters where processed by the owner component
  private ownerComponentQueryParameterSubject = new Subject<OwnerQueryProcessed>();
  ownerComponentQueryParameterAction$ = this.ownerComponentQueryParameterSubject.asObservable();

  //To warn when the marketplace changed
  private marketplaceChanged = new Subject<any>();
  marketplaceChangedAction$ = this.marketplaceChanged.asObservable();

  //To warn when the country changed
  private countryChanged = new Subject<any>();
  countryChangedAction$ = this.countryChanged.asObservable();

   //To warn when the brand changed
   private brandChanged = new Subject<any>();
   brandChangedAction$ = this.brandChanged.asObservable();

   onBrandChanged(brand : string, brands:string[])
  {
    this.brandChanged.next({id:brand, brands:brands});
  }
  onMarketplaceChanged(id : string, marketplaces:Marketplace[])
  {
    this.marketplaceChanged.next({id:id, marketplaces:marketplaces});
  }
  onCountryChanged(id : string, countries:Country[])
  {    
    this.countryChanged.next({id,countries:countries});
  }
  onOwnerQueryParameterFinished(data : OwnerQueryProcessed): void {
    this.ownerComponentQueryParameterSubject.next(data);
  } 
    
  getOwners(): Observable<Owner[] | EntityTrackerError> {
    let date = new Date();
    
    let url = `${environment.omegaConsoleAPIUrl}Owners`;
    return this.http.get<OwnerModel[]>(url).pipe(   
      map(        
        owners => 
        {    
          date = new Date();
          return this.authService.getOwnersFilters(owners);
        }
      ),
      catchError(err => this.handleHttpError(err))
    )
  }  

  
  
  private ownerChangeSubject = new Subject<{ownerId:string,useMarketplaceId:boolean}>();
  ownerChangeAction$ = this.ownerChangeSubject.asObservable();
   //fill marketplaces with the received new owner
   marketplaces$ = this.ownerChangeAction$
   .pipe
   (
     switchMap(data => {
      if (data.ownerId !== '' && data.ownerId !== undefined) {
        let params = new HttpParams();
        params = params.append('countrySource',data.ownerId);
        let url = `${environment.omegaConsoleAPIUrl}MarketplaceDelegations`;
        return this.http.get<MarketplaceModel[]>(url, { params: params }).pipe(
          
          map(marketplaces => marketplaces.sort((a, b) => (a.Name > b.Name) ? -1 : 1).map(
            marketplaceApi => new Marketplace(data.ownerId, marketplaceApi.Name,
              data.useMarketplaceId ? String(marketplaceApi.MarketplaceId) : String(marketplaceApi.Id))
          )),
          catchError(err => this.handleHttpError(err))
        )
      }
      let mks: Marketplace[] = [];
      return of(mks)
    })
  );
  countries$ = this.ownerChangeAction$
  .pipe
   (
     switchMap(data => {
      if (data.ownerId !== '' && data.ownerId !== undefined) {
        let params = new HttpParams();
        params = params.append('countrySource', data.ownerId);
        let url = `${environment.omegaConsoleAPIUrl}Owners/${data.ownerId}/Countries`;
        return this.http.get<CountryModel[]>(url, { params: params })
        .pipe(
          map(countries => 
            {
              return this.authService.getCountriesFilters(data.ownerId,countries);
            }
          ),
          catchError(err => this.handleHttpError(err))
        )
      }
      let countries: Country[] = [];
      return of(countries)
    })
  );

  onOwnerChange(owner:string, useMarketplaceId:boolean=false)
  {
     this.ownerChangeSubject.next({ownerId:owner, useMarketplaceId:useMarketplaceId});
  }
  private masterDataUrl = `${environment.omegaConsoleAPIUrl}Masters`;
  //fill brands with the received new owner
  brands$ = this.ownerChangeAction$
  .pipe
  (
    switchMap(data => {
      if (data.ownerId != "") {
        let params = new HttpParams();
        params = params.append('field', "brand");
        
       return this.http.get<MasterDataTenantModel[]>(`${this.masterDataUrl}/${data.ownerId}`, { params: params })
        .pipe(   
          map(brands => (brands?.length>0 ? brands?.map(brand => brand.value) : new Array(''))))
          catchError(err => this.handleHttpError(err))
        
      }
      else {
        return of(new Array(''))
      }
    })
  );
}

Me falta de cubrir el código de los switchmap de marketplaces$, countries$ y brands$

Esto es lo que tengo:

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
    authMockService = jasmine.createSpyObj(['getOwnersFilters']);
    authMockService.getOwnersFilters.and.returnValue(OWNERSAUTH);      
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
    //TestBed.get -> TestBed.inject
    httpTestingController = TestBed.inject(HttpTestingController);
    service=TestBed.inject(OwnersService);
  });
  afterEach(async() => {
    httpTestingController.verify();
  });

  it('should return owners when get owners in service is used', () => {
    service.getOwners()
    .subscribe({
        next: (data) => { 
            expect((<Owner[]>data).length).toBe(OWNERSAUTH.length); 
            expect((<Owner[]>data)[0].code).toBe(OWNERSAUTH[0].code); 
            expect((<Owner[]>data)[0].name).toBe(OWNERSAUTH[0].name); 
        }
    });
    let req:TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners`);    
    expect(req.request.method).toEqual('GET');
    req.flush(OWNERS);
    httpTestingController.verify();
  });
  it('should return EntityTrackerError if api call fails', () => {
    service.getOwners()
    .subscribe(
      {
        next : () =>{
          console.log('Is not called');
          fail('here, why?');
        },
        error : (error)=>{
          expect((<EntityTrackerError>error).errorNumber=100);
        }
      });     
    let req:TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners`);    
    expect(req.request.method).toEqual('GET');
    req.flush("some error", { status: 500, statusText: "Error" });
    httpTestingController.verify();
  }); 
});
