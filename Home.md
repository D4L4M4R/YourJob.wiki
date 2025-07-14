El servicio es así:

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
