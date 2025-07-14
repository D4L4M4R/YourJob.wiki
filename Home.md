Ahora este:

import { Injectable } from '@angular/core';
import { Observable, catchError, of, retry, throwError, map, Subject } from 'rxjs';
import { Partner } from './partner';
import { HttpClient, HttpErrorResponse, HttpHeaders } from '@angular/common/http';
import { EntityTrackerError } from '../core/entityTrackerError';
import { Marketplace } from '../shared/owners/owner';
import { environment } from './../../environments/environment';
import { OmegaServiceBase } from '../core/omegaServiceBase.service';
import { MatDialog } from '@angular/material/dialog';

@Injectable({
  providedIn: 'root'
})


export class PartnersService extends OmegaServiceBase {

  url = environment.uriPartner+'partners';

  constructor(private http:HttpClient) { super(); }

  getPartners(): Observable<Partner[] | EntityTrackerError> {    
    console.log(`getPartners ${this.url}`);
      return this.http.get<Partner[]>(this.url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  getPartnersCombo(): Observable<Marketplace[] | EntityTrackerError> {     
    return this.http.get<Partner[]>(this.url)  
    .pipe(
      map(response => response.map(
        partner => new Marketplace("",partner.name, partner.Code)
      )),      
      catchError(err => this.handleHttpError(err))
    );
}

  getPartner(code:string): Observable<Partner | EntityTrackerError> {    
    if(code==='0')
    {
      return of(new Partner('0',undefined,undefined,undefined,undefined,undefined,false,{},undefined,false));
    }
    return this.http.get<Partner>(`${this.url}/${code}`)
    .pipe(      
      catchError(err => this.handleHttpError(err))
    );
}
  savePartner(value: Partner):Observable<Partner | EntityTrackerError> {
   
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.post<Partner>(this.url,value,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updatePartner(value: Partner): Observable<Partner | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    const url = `${this.url}`;
    return this.http.put<Partner>(url, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  deletePartner(partnerCode: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${this.url}/${partnerCode}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
}


Ya tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HttpTestingController, TestRequest, provideHttpClientTesting } from '@angular/common/http/testing';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { PartnersService } from './partners.service';
import { Partner } from './partner';
import { EntityTrackerError } from '../core/entityTrackerError';
import { environment } from 'src/environments/environment';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('Partner Service', () => {
  let service: PartnersService;
  let fixture: ComponentFixture<PartnersService>;
  let httpTestingController: HttpTestingController;

  let PARTNERS = [
    {
        id: '',
        Code: '',
        name: '', 
        locale: '', 
        CountrySource: '',
        countryURL: '',
        isSync : false,
        settings : [],
        tenant: '', 
        waitForValidation: false,
      }
  ];

  beforeEach(async () => {
    await TestBed.configureTestingModule({
    imports: [MatDialogModule, FormsModule],
    providers: [PartnersService, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
})
    .compileComponents();
    //TestBed.get -> TestBed.inject
    httpTestingController = TestBed.inject(HttpTestingController);
    service=TestBed.inject(PartnersService);
  });
  afterEach(async() => {
    httpTestingController.verify();
  });

  it('should return partners when getpartners service is used', () => {
    service.getPartners()
    .subscribe((data) => { 
        console.log('step 3: Expect service call');
        expect((<Partner[]>data).length).toBe(PARTNERS.length); 
    });
    let req:TestRequest = httpTestingController.expectOne(`${environment.uriPartner}partners`);    
    expect(req.request.method).toEqual('GET');
    req.flush(PARTNERS);
  });
  it('should return EntityTrackerError if api call fails', () => {
    service.getPartners()
    .subscribe(
      {
        next: () => { 
          console.log('Is not called');
          fail('here, why?');
        },
        error: (error) => {
          expect((<EntityTrackerError>error).errorNumber=100);
        }
      });
    let req:TestRequest = httpTestingController.expectOne(`${environment.uriPartner}partners`);    
    expect(req.request.method).toEqual('GET');
    req.flush("some error", { status: 500, statusText: "Error" });
  });
});
