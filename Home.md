Necesito hacer tests para las clases y componentes de Angular que hemos estado usando.
Vamos a empezar con los más fáciles.

Para el servicio campaign-modification-form-status.service.ts que tiene este código:

import { Injectable } from "@angular/core";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { Subject } from "rxjs";

@Injectable({
  providedIn: 'root'
})

export class CampaignModificationFormStatusService extends OmegaServiceBase {

  private sendAPIAction = new Subject();
  sendAPI$ = this.sendAPIAction.asObservable();
  sendAPI(){
    this.sendAPIAction.next('');
  }

  private formStatuses = new Subject<Map<TabType, boolean>>();
  formStatuses$ = this.formStatuses.asObservable();

  private map = new Map<TabType,boolean>();
  setFormStatuses(formName: TabType, status: boolean) {
    if(this.map.get(formName) && status === false) {
      console.log('FORM_STATUS:Now is false:'+TabType[formName]);
    }else{
      //Only set if is not in the array
      this.map.set(formName,status);
      this.formStatuses.next(this.map);   
      console.log('FORM_STATUS:setting '+TabType[formName]+' to '+status); 
    }
  }
  getFormStatuses(formName: TabType) {
    return this.map.get(formName);
  }
  getAllFormStatuses() : Map<TabType,boolean> {
    return this.map;
  }
  resetFormStatuses() {
    this.map.clear();
  }
}

export class TabStatus {
  constructor(
    public dirty: boolean = false,
    public tabName: TabType) {

  }
}
export enum TabType {
  Metadata,
  Images,
  LoanPrices,
  LeasingPrices,
  SalePrices,
  Notes
}

Quiero cubrir la clase con shallow tests