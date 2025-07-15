Ahora este:

import { HttpClient, HttpHeaders, HttpResponse } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable, catchError, retry } from "rxjs";
import { EntityTrackerError } from "../../core/entityTrackerError";
import { IMarketplaceDelegation } from "../countryreactivedelegations/marketplaceDelegation";
import { CountryDelegation } from './countryDelegation'
import { environment } from "src/environments/environment";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";

@Injectable({ providedIn: 'root' })
export class CountryDelegationService extends OmegaServiceBase{

  private urlOwners = 'Owners/'; 
  private urlCD = '/CountryDelegations';
  constructor(private http: HttpClient) { super(); }

  //Get ALL products
  getAllCountryDelegation(ownerCode: string): Observable<HttpResponse<Array<CountryDelegation>>> {
    return this.http.get<CountryDelegation[]>(
      `${environment.omegaConsoleAPIUrl}${this.urlOwners}${ownerCode}${this.urlCD}`, { observe: 'response' });
  }

  // Get ONE product  
  getOneCountryDelegation(ownerCode: string, id: string): Observable<CountryDelegation | EntityTrackerError> {
    return this.http.get<CountryDelegation>(`${environment.omegaConsoleAPIUrl}${this.urlOwners}${ownerCode}${this.urlCD}/${id}`)
      .pipe(
        catchError(err=> this.handleHttpError(err))
      );
  }
  deleteCountryDelegation(ownerCode: string, id: number): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${environment.omegaConsoleAPIUrl}${this.urlOwners}${ownerCode}${this.urlCD}/${id}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
  saveCountryDelegation(value: CountryDelegation):Observable<CountryDelegation | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.countrySource;
    return this.http.post<CountryDelegation>(`${environment.omegaConsoleAPIUrl}${this.urlOwners}${countryCode}${this.urlCD}`,value,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updateCountryDelegation(value: CountryDelegation): Observable<CountryDelegation | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.countrySource;
    let id = value.id;
    const url = `${environment.omegaConsoleAPIUrl}${this.urlOwners}${countryCode}${this.urlCD}/${id}`;
    return this.http.put<CountryDelegation>(url, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  getMarketplaceDelegations(): Observable<IMarketplaceDelegation[]> {
    var localUrl = 'api/marketplacedelegations/marketplacedelegations.json';
    var url = `${environment.omegaConsoleAPIUrl}MarketplaceDelegations`;
    return this.http.get<IMarketplaceDelegation[]>(url);
  }
}
