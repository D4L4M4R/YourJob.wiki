De este servicio solo los métodos:

import { HttpClient, HttpHeaders } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { catchError, Observable, Subject, switchMap } from "rxjs";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { environment } from "src/environments/environment";
import { AdvantageCodeModel, AllDataModel, CreateOrReplaceCampaignModel, OffersCreateEmptyOffersVM, OffersCreateFields, OffersCreateViewModel, OffersTextsCreateFields, SpecialOffersSearchVM } from "./special-offers-wizard";

@Injectable({
  providedIn: 'root'
})

export class SpecialOffersWizardService extends OmegaServiceBase {

  constructor(private http: HttpClient) {
    super();
  }

  private stepSubject = new Subject<string>();
  stepAction$ = this.stepSubject.asObservable();
  stepCriteriaChanged(step: string): void {
    this.stepSubject.next(step);
  }

  step$ = this.stepAction$
    .pipe
    (
      switchMap(step => {
        return step
      })
    );

  private searchSubject = new Subject<SpecialOffersSearchVM>();
  searchAction$ = this.searchSubject.asObservable();
  searchCriteriaChanged(specialOffersSearchVM: SpecialOffersSearchVM): void {
    this.searchSubject.next(specialOffersSearchVM);
  }

  search$ = this.searchAction$
    .pipe
    (
      switchMap(specialOffersSearchVM => {

        return this.CallToSearch(specialOffersSearchVM);
      })
    );

  public CallToSearch(specialOffersSearchVM: SpecialOffersSearchVM): Observable<AdvantageCodeModel> {
    let UrlPath = environment.uriSpecialOffers + "AdvantageCodes/" + specialOffersSearchVM.code + "?externalId=" + specialOffersSearchVM.externalId;

    const headers = new HttpHeaders(
      {
        'x-saleschannel': specialOffersSearchVM.channel!,
        'x-partner': specialOffersSearchVM.partner!,
        'x-country': specialOffersSearchVM.locale!
      });

    return this.http.get<AdvantageCodeModel>(UrlPath, { headers: headers })
      .pipe(

        catchError(err => this.handleHttpErrorDeclarative(err)));
  }

  private saveUpdateSubject = new Subject<CreateOrReplaceCampaignModel>();
  saveUpdateAction$ = this.saveUpdateSubject.asObservable();
  saveUpdateCriteriaChanged(createOrReplaceCampaignModel: CreateOrReplaceCampaignModel): void {
    this.saveUpdateSubject.next(createOrReplaceCampaignModel);
  }

  saveUpdate$ = this.saveUpdateAction$
    .pipe
    (
      switchMap(createOrReplaceCampaignModel => {

        let UrlPath = environment.uriSpecialOffers + "campaigns/eid/" + createOrReplaceCampaignModel.externalId;
        let jsonValue = JSON.stringify(createOrReplaceCampaignModel);
        const headers = new HttpHeaders(
          {
            'x-saleschannel': createOrReplaceCampaignModel.channel!,
            'x-partner': createOrReplaceCampaignModel.partner!,
            'x-country': createOrReplaceCampaignModel.country!,
            'Content-Type': 'application/json'
          });

        return this.http.put<AdvantageCodeModel>(UrlPath, jsonValue, { headers })
          .pipe(
            catchError(err => this.handleSpecialOffersHttpErrorDeclarative(err)))
      })
    );

  emptyAllDataModel(data:AllDataModel | undefined) {
    if(data)
    {   
      data.specialOffersSearchVM = new SpecialOffersSearchVM("", "", "ALD", "", "carmarketB2C");
      data.advantageCodeModel = new AdvantageCodeModel();
      data.offersCreateEmptyOffersVM = new OffersCreateEmptyOffersVM();
      data.offersCreateViewModel = new OffersCreateViewModel();
    }
  }


  resetAllDataModel(data: AllDataModel | undefined) {
    if(data)
    {
      data.advantageCodeModel = new AdvantageCodeModel();
      data.offersCreateEmptyOffersVM = new OffersCreateEmptyOffersVM();
      data.offersCreateViewModel = new OffersCreateViewModel();
    }
  }

  emptyOffer(): OffersCreateFields {
    let offersCreateFields = new OffersCreateFields();
    offersCreateFields.amount = '';
    offersCreateFields.financeMode = '';
    offersCreateFields.fuelTypes = '';
    offersCreateFields.location = '';
    offersCreateFields.make = '';
    offersCreateFields.maxPrice = '';
    offersCreateFields.minPrice = '';
    offersCreateFields.model = '';
    offersCreateFields.type = '';

    return offersCreateFields;
  }

  emptyText(): OffersTextsCreateFields {
    let offersTextsCreateFields = new OffersTextsCreateFields();
    offersTextsCreateFields.culture = '';
    offersTextsCreateFields.disclaimer = '';
    offersTextsCreateFields.label = '';

    return offersTextsCreateFields;
  }
}