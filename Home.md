Tengo este servicio en Angular:

import { Injectable } from '@angular/core';
import { Observable, Subject } from 'rxjs';
import { CampaignMarketplaceDetail, CampaignMarketplaceModify, PricingDetail, SalePriceDetail } from '../../campaign-detail';
import { CampaignMarketplaceDetailConfig } from './campaignMarketplaceDetailConfig';

@Injectable({
  providedIn: 'root'
})
export class MarketPricingsService {

  private marketplacesPricesConfig: CampaignMarketplaceDetailConfig[] = [];
  private marketplacesPricesConfigSubject = new Subject<CampaignMarketplaceDetailConfig[]>();
  public marketplacesPrices$: Observable<CampaignMarketplaceDetailConfig[]> = this.marketplacesPricesConfigSubject.asObservable();

  setAllMarketplacePrices(
    campaignMarketplacesDetails: CampaignMarketplaceDetail[] | undefined,
    leasePricings: PricingDetail[] | undefined,
    salePrices: SalePriceDetail[] | undefined,
    loanPrices: PricingDetail[] | undefined
  ): void {
    if (campaignMarketplacesDetails) {
      let withLoanGlobal: boolean = loanPrices!=undefined && loanPrices.length > 0;
      let withLeaseGlobal: boolean = leasePricings!==undefined && leasePricings.length > 0;
      let withCashGlobal: boolean = salePrices!==undefined && salePrices.length > 0;
      this.marketplacesPricesConfig = campaignMarketplacesDetails.map(detail => new CampaignMarketplaceDetailConfig(detail,withLeaseGlobal,withLoanGlobal,withCashGlobal));
    }
  }  

  setLeasePrices(marketplaceId: string, prices: PricingDetail[]): void {
    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPricesConfig[index].pricings = prices;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLoanPrices(marketplaceId: string, prices: PricingDetail[]): void {
    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPricesConfig[index].loanPrices = prices;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setSalePrice(marketplaceId: string, price: SalePriceDetail): void {
    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPricesConfig[index].salePrices = [price];

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }
  
  setLeaseAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config) {
      config.leaseAvailableChecked = checked;

      if (!config.availableFinanceModes) {
        config.availableFinanceModes = [];
      }

      if (checked) {
        if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('lease')) {
          config.availableFinanceModes.push('lease');
        }
      } else {
        config.availableFinanceModes = config.availableFinanceModes.filter(
          item => item.toLowerCase() !== 'lease'
        );
      }
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setSaleAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config) {
      config.saleAvailableChecked = checked;

      if (!config.availableFinanceModes) {
        config.availableFinanceModes = [];
      }

      if (checked) {
        if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('sale')) {
          config.availableFinanceModes.push('sale');
        }
      } else {
        config.availableFinanceModes = config.availableFinanceModes.filter(
          item => item.toLowerCase() !== 'sale'
        );
      }
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLoanAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config) {
      config.loanAvailableChecked = checked;

      if (!config.availableFinanceModes) {
        config.availableFinanceModes = [];
      }

      if (checked) {
        if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('loan')) {
          config.availableFinanceModes.push('loan');
        }
      } else {
        config.availableFinanceModes = config.availableFinanceModes.filter(
          item => item.toLowerCase() !== 'loan'
        );
      }
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLeaseGlobalInfoChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config)
      config.leaseGlobalInfoChecked = checked;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLoanGlobalInfoChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config)
      config.loanGlobalInfoChecked = checked;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setSaleGlobalInfoChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config)
      config.saleGlobalInfoChecked = checked;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  getMarkeplacePricesDetailConfig(marketplaceId: string): CampaignMarketplaceDetailConfig | undefined {
    const marketplaceDetail = this.marketplacesPricesConfig.find(detail =>
      detail.marketplaceId == marketplaceId
    );

    return marketplaceDetail;
  }

  getCampaignMarketplaceModify(marketplaceId: string): CampaignMarketplaceModify | undefined {
    const found = this.marketplacesPricesConfig.find(mk => mk.marketplaceId === marketplaceId);
    return found ? this.transformMarketplace(found) : undefined;
  }

  private transformMarketplace(mkc: CampaignMarketplaceDetailConfig): CampaignMarketplaceModify {
    return {
      availableFinanceModes : mkc.availableFinanceModes ? [...mkc.availableFinanceModes] : [],
      pricings: mkc.customLeasePricings?[...mkc.customLeasePricings]:undefined,
      loanPrices: mkc.customLoanPricings?[...mkc.customLoanPricings]:undefined,
      salePrices: mkc.customSalePricings?[...mkc.customSalePricings]:undefined,
    };
  }
}




import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from "../../campaign-detail";

export class CampaignMarketplaceDetailConfig {
    pricings: PricingDetail[] | undefined;
    salePrices: SalePriceDetail[] | undefined;
    loanPrices: any[] | undefined;
    availableFinanceModes: string[] | undefined;
    private _marketplaceId: string | undefined;
    public get marketplaceId(): string | undefined {
        return this._marketplaceId;
    }    
    thereIsLeaseGlobalInfo: boolean = false;
    thereIsLoanGlobalInfo: boolean = false;
    thereIsSaleGlobalInfo: boolean = false;
    leaseAvailableChecked: boolean = false;
    loanAvailableChecked: boolean = false;
    saleAvailableChecked: boolean = false;
    leaseGlobalInfoChecked: boolean = true;
    loanGlobalInfoChecked: boolean = true;
    saleGlobalInfoChecked: boolean = true;
    constructor(detail:CampaignMarketplaceDetail, withLeaseGlobal:boolean,withLoanGlobal:boolean,withCashGlobal:boolean){
        this._marketplaceId = detail.marketplaceId;
        this.availableFinanceModes = detail.availableFinanceModes ? [...detail.availableFinanceModes]: [];
        this.leaseAvailableChecked = !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease'));
        this.loanAvailableChecked = !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan'));
        this.saleAvailableChecked = !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale'));

        this.thereIsLeaseGlobalInfo = withLeaseGlobal;
        this.thereIsLoanGlobalInfo = withLoanGlobal;
        this.thereIsSaleGlobalInfo = withCashGlobal;

        this.leaseGlobalInfoChecked = withLeaseGlobal 
        && !(detail.pricings!==null && detail.pricings!==undefined && detail.pricings?.length > 0) 
        && (detail.availableFinanceModes!=null && detail.availableFinanceModes!==undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease'));

        this.loanGlobalInfoChecked = withLoanGlobal 
        && !(detail.loanPrices!==null && detail.loanPrices!==undefined && detail.loanPrices?.length > 0) 
        && (detail.availableFinanceModes!=null && detail.availableFinanceModes!==undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan'));

        this.saleGlobalInfoChecked = withCashGlobal 
        && !(detail.salePrices!==null && detail.salePrices!==undefined && detail.salePrices?.length > 0) 
        && (detail.availableFinanceModes!=null && detail.availableFinanceModes!==undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale'));

        this.pricings = (!!detail.pricings && detail.pricings.length > 0) ? detail.pricings : undefined;
        this.loanPrices = (!!detail.loanPrices && detail.loanPrices.length > 0) ? detail.loanPrices : undefined;
        this.salePrices = (!!detail.salePrices && detail.salePrices.length > 0) ? detail.salePrices : undefined;
    }

    get customLeasePricings() : PricingDetail[] | undefined{
        if(this.leaseAvailableChecked){
            if(!this.thereIsLeaseGlobalInfo){
                return this.pricings;
            }else{
                if(!this.leaseGlobalInfoChecked){
                    return this.pricings;
                }
            }
        }
        return undefined;
    }
    get customSalePricings() : SalePriceDetail[] | undefined{
        if(this.saleAvailableChecked){
            if(!this.thereIsSaleGlobalInfo){
                return this.salePrices;
            }else{
                if(!this.saleGlobalInfoChecked){
                    return this.salePrices;
                }
            }
        }
        return undefined;
    }
    get customLoanPricings() : any[] | undefined{
        if(this.loanAvailableChecked){
            if(!this.thereIsLoanGlobalInfo){
                return this.loanPrices;
            }else{
                if(!this.loanGlobalInfoChecked){
                    return this.loanPrices;
                }
            }
        }
        return undefined;
    }

    
}

export class CampaignMarketplaceModify {
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: any[] | undefined
  availableFinanceModes: string[] | undefined
}