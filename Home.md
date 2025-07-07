De este componente:

import { Injectable } from '@angular/core';
import { BehaviorSubject, catchError, Observable, of, Subject } from 'rxjs';
import { CampaignMarketplaceModify, EditingPricingData, FormStatusByType, PricingDetail, SalePriceDetail } from '../campaign-detail';
import { OmegaServiceBase } from 'src/app/core/omegaServiceBase.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { PricingType } from 'src/app/enums/pricingType';
import { EnumStatusApiCall } from 'src/app/enums/enumStatusApiCall';
import { environment } from 'src/environments/environment';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { CallAPIResult } from 'src/app/core/common';

@Injectable({
  providedIn: 'root'
})
export class PricingService extends OmegaServiceBase {
  constructor(private http: HttpClient) {
    super();
  }

  private formStatusSubject = new Subject<FormStatusByType>();
  public formStatusAction$: Observable<FormStatusByType> = this.formStatusSubject.asObservable();

  setFormStatus(formStatus: FormStatus, type: PricingType): void {
    this.formStatusSubject.next({ formStatus, type });
  }


  private editingPricingIdSubject = new Subject<EditingPricingData>();
  public editingPricingIdAction$: Observable<EditingPricingData> = this.editingPricingIdSubject.asObservable();

  setCurrentPricing(data: EditingPricingData): void {    
    this.editingPricingIdSubject.next(data);
  }

  deletePricings(campaignId: string, marketplaceId: string, countrySource: string, hasChanged: boolean, draft: boolean): Observable<any> {
      const urlPricings = `${environment.uriOmega}Campaigns/${draft?"drafts/":""}${campaignId}/Marketplaces/${marketplaceId}/Prices?countrySource=${countrySource}`;
  
      if (!hasChanged)
        return of({ status: EnumStatusApiCall.NoCall, message: EnumStatusApiCall.NoCall });
  
      return this.http.delete(urlPricings, {responseType: 'text' as 'json'}).pipe(
        //retry(3)
        catchError(this.handleHttpErrorWithNoError)
      );
    }
  
    updatePricings(campaignId: string, marketplaceId: string, campaignMarketplaceDetail: CampaignMarketplaceModify, countrySource: string, draft: boolean): Observable<Object | CallAPIResult> {

      console.log('updatePricings: ');
      console.log(campaignMarketplaceDetail);

      const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
      const urlPricings = `${environment.uriOmega}Campaigns/${draft?"drafts/":""}${campaignId}/Marketplaces/${marketplaceId}/Prices?countrySource=${countrySource}`;
  
      return this.http.put(urlPricings, campaignMarketplaceDetail, {headers: headers, responseType: 'text' as 'json'}).pipe(
        catchError(this.handleHttpErrorWithNoError)
      );    
    }
}

Necesito tests para los métodos deletePricings y updatePricings.
Además quiero que en los tests se compruebe que la ruta sea correcta