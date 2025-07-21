Ahora necesito cubrir el 80· de esto:

import { HttpClient, HttpHeaders } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable, catchError, retry, of } from "rxjs";
import { EntityTrackerError } from '../core/entityTrackerError';
import { OmegaServiceBase } from "../core/omegaServiceBase.service";
import { OwnerModel } from "../model/ownerModel";
import { environment } from "src/environments/environment";

@Injectable({
  providedIn: 'root'
})
export class OwnerService extends OmegaServiceBase {

  private url = `${environment.omegaConsoleAPIUrl}Owners/`;
  private urlOmegaApi = `${environment.uriOmega}Owners/`;
  constructor(private http: HttpClient) {
    super();
  }


  getOwners(): Observable<OwnerModel[] | EntityTrackerError>{
    return this.http.get<OwnerModel[]>(this.url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  // Get one product
  // Since we are working with a json file, we can only retrieve all products
  // So retrieve all products and then find the one we want using 'map'
  getOwner(code: string): Observable<OwnerModel | EntityTrackerError> {
    if(code==='0')
    {
      return of(new OwnerModel(0,undefined,undefined,undefined,undefined,undefined));
    }
    return this.http.get<OwnerModel>(this.url+code)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }
  saveOwner(value: OwnerModel):Observable<OwnerModel | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.post<OwnerModel>(this.url,value,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updateOwner(value: OwnerModel): Observable<OwnerModel | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.countryCode;
    const url = `${this.url}${countryCode}`;
    return this.http.put<OwnerModel>(url, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  deleteOwner(ownerCode: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${this.url}${ownerCode}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
  deleteOwnerInfo(ownerCode: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${this.url}${ownerCode}/CampaignInfo`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
}


Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HttpTestingController, TestRequest, provideHttpClientTesting } from '@angular/common/http/testing';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { EntityTrackerError } from '../core/entityTrackerError';
import { OwnerService } from './owner.service';
import { OwnerModel } from '../model/ownerModel';
import { RouterTestingModule } from '@angular/router/testing';
import { environment } from 'src/environments/environment';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('Owner Service unit tests', () => {
  let service: OwnerService;
  let fixture: ComponentFixture<OwnerService>;
  let httpTestingController: HttpTestingController;

  let OWNERS = [
    {
        id: '1',
        countryCode: 'ES',
        countryModelName: '', 
        locale: '', 
        tenant: '', 
        subscription: '',
        lightCancellation: false,
      },
      {
        id: '2',
        countryCode: 'FR',
        countryModelName: '', 
        locale: '', 
        tenant: '', 
        subscription: '',
        lightCancellation: false,
      }
  ];

  beforeEach(async () => {
    await TestBed.configureTestingModule({
    imports: [MatDialogModule, FormsModule, RouterTestingModule],
    providers: [OwnerService, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
})
    .compileComponents();
    //TestBed.get -> TestBed.inject
    httpTestingController = TestBed.inject(HttpTestingController);
    service=TestBed.inject(OwnerService);
  });
  afterEach(async() => {
    httpTestingController.verify();
  });

  it('should return owners when get owners in service is used', () => {
    service.getOwners()
    .subscribe((data) => { 
        console.log('step 3: Expect service call');
        expect((<OwnerModel[]>data).length).toBe(OWNERS.length); 
    });
    console.log('step 1 -> Do a call');
    let req:TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners/`);    
    console.log('step 1: Expect');
    expect(req.request.method).toEqual('GET');
    //Response same owners
    console.log('step 2: Flush');
    //Move forward when they execute...
    req.flush(OWNERS);
    console.log('step 4: Verify');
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
    console.log('step 1 -> Do a call');
    let req:TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners/`);    
    console.log('step 1: Expect');
    expect(req.request.method).toEqual('GET');
    //Response same owners
    console.log('step 2: Flush');
    //Move forward when they execute...
    req.flush("some error", { status: 500, statusText: "Error" });
    console.log('step 4: Verify');
    httpTestingController.verify();
  });

  it('should return one owner when get owner in service is used', () => {
    service.getOwner('ES')
    .subscribe((data) => { 
        console.log('step 3: Expect service call');
        expect((<OwnerModel>data).countryCode).toBe('ES'); 
    });
    console.log('step 1 -> Do a call');
    let req:TestRequest = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES`);   
    console.log('step 1: Expect');
    expect(req.request.method).toEqual('GET');
    //Response same owner
    console.log('step 2: Flush');
    //Move forward when they execute...
    req.flush(OWNERS[0]);
    console.log('step 4: Verify');
    httpTestingController.verify();
  });
});
