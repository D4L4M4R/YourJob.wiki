ERROR NullInjectorError: R3InjectorError(_OwnerModule)[_OwnerService -> _OwnerService -> _HttpClient -> _HttpClient]: 
  NullInjectorError: No provider for _HttpClient!
    at NullInjector.get (core.mjs:1651:21)
    at R3Injector.get (core.mjs:2175:27)
    at R3Injector.get (core.mjs:2175:27)
    at injectInjectorOnly (core.mjs:1107:36)
    at Module.ɵɵinject (core.mjs:1113:40)
    at Object.OwnerService_Factory [as factory] (owner.service.ts:12:26)
    at core.mjs:2288:35
    at runInInjectorProfilerContext (core.mjs:879:5)
    at R3Injector.hydrate (core.mjs:2287:11)
    at R3Injector.get (core.mjs:2166:23)




Este es el OwnerService:

import { HttpClient, HttpHeaders } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable, catchError, retry, of } from "rxjs";
import { OmegaServiceBase } from "../core/omegaServiceBase.service";
import { OwnerModel } from "../model/ownerModel";
import { EntityTrackerError } from "../core/entityTrackerError";
import { environment } from "../environments/environment";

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
    return this.http.delete<void>(`${this.urlOmegaApi}${ownerCode}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
}
