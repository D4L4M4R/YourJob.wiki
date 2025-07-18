Ahora necesito cubrir este service:

import { HttpClient, HttpHeaders, HttpResponse } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable, catchError, tap, retry } from "rxjs";
import { EntityTrackerError } from "../../core/entityTrackerError";
import { Country } from "./country";
import { environment } from "src/environments/environment";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";

@Injectable({ providedIn: 'root' })
export class CountriesService extends OmegaServiceBase {

  private urlOwners = 'Owners/';
  private urlCountries = '/Countries';
  constructor(private http: HttpClient) { super(); }

  //Get ALL products
  getAllCountries(ownerCode: string): Observable<HttpResponse<Array<Country>>> {
    return this.http.get<Country[]>(
      `${environment.omegaConsoleAPIUrl}${this.urlOwners}${ownerCode}${this.urlCountries}`, { observe: 'response' });
  }

  // Get ONE product  
  getOneCountry(ownerCode: string, code: string): Observable<Country | EntityTrackerError> {
    return this.http.get<Country>(`${environment.omegaConsoleAPIUrl}${this.urlOwners}${ownerCode}${this.urlCountries}/${code}`)
      .pipe(
        tap(data => console.log('All: ', JSON.stringify(data))),
        catchError(err => this.handleHttpError(err))
      );
  }
  deleteCountry(ownerCode: string, code: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${environment.omegaConsoleAPIUrl}${this.urlOwners}${ownerCode}${this.urlCountries}/${code}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
  saveCountry(value: Country):Observable<Country | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.OwnerCode;
    return this.http.post<Country>(`${environment.omegaConsoleAPIUrl}${this.urlOwners}${countryCode}${this.urlCountries}`,value,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updateCountry(value: Country): Observable<Country | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.OwnerCode;
    let code = value.CountryCode;
    const url = `${environment.omegaConsoleAPIUrl}${this.urlOwners}${countryCode}${this.urlCountries}/${code}`;
    return this.http.put<Country>(url, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }

}
