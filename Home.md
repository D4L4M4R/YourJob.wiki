Ahora este:

import { Injectable } from '@angular/core';
import { Observable, catchError, of, retry } from 'rxjs';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { EntityTrackerError } from '../core/entityTrackerError';
import { environment } from '../../environments/environment';
import { OmegaServiceBase } from '../core/omegaServiceBase.service';
import { Resource } from './resource';

@Injectable({
  providedIn: 'root'
})


export class ResourcesService extends OmegaServiceBase {

  urlResources = environment.uriLanding+'Resources';

  constructor(private http:HttpClient) { super(); }

  getResources(): Observable<Resource[] | EntityTrackerError> {    

    return this.http.get<Resource[]>(`${this.urlResources}`)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  getResourceDetail(id:string): Observable<Resource | EntityTrackerError> {    
    if(id==='0')
    {
      return of(new Resource('',[]));
    }
    return this.http.get<Resource>(`${this.urlResources}/${id}`)
    .pipe(      
      catchError(err => this.handleHttpError(err))
    );
  }
  saveResource(value: Resource):Observable<Resource | EntityTrackerError> {
   
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.post<Resource>(this.urlResources, value,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updateResource(value: Resource): Observable<Resource | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.put<Resource>(`${this.urlResources}/${value.id}`, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  deleteResource(id: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${this.urlResources}/${id}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
}

Del que necesito test para los métodos getResourceDetail, saveResource, updateResource y deleteResource

Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HttpTestingController, TestRequest, provideHttpClientTesting } from '@angular/common/http/testing';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { EntityTrackerError } from '../core/entityTrackerError';
import { environment } from 'src/environments/environment';
import { ResourcesService } from './resources.service';
import { Resource } from './resource';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('Resources Service', () => {
  let service: ResourcesService;
  let fixture: ComponentFixture<ResourcesService>;
  let httpTestingController: HttpTestingController;

  let resources = [
    {
        id: '',
        i18nitems : [],
      }
  ];

  beforeEach(async () => {
    await TestBed.configureTestingModule({
    imports: [MatDialogModule, FormsModule],
    providers: [ResourcesService, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
})
    .compileComponents();
    //TestBed.get -> TestBed.inject
    httpTestingController = TestBed.inject(HttpTestingController);
    service=TestBed.inject(ResourcesService);
  });
  afterEach(async() => {
    httpTestingController.verify();
  });

  it('should return resources when get resources service is used', () => {
    service.getResources()
    .subscribe((data) => { 
        console.log('step 3: Expect service call');
        expect((<Resource[]>data).length).toBe(resources.length); 
    });
    let req:TestRequest = httpTestingController.expectOne(environment.uriLanding+'Resources');    
    expect(req.request.method).toEqual('GET');
    req.flush(resources);
  });
  it('should return EntityTrackerError if api call fails', () => {
    service.getResources()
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
    let req:TestRequest = httpTestingController.expectOne(environment.uriLanding+'Resources');    
    expect(req.request.method).toEqual('GET');
    req.flush("some error", { status: 500, statusText: "Error" });
  });
});
