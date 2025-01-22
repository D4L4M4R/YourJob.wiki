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
  ): CampaignMarketplaceDetailConfig[] {
    if (campaignMarketplacesDetails) {
      let withLoanGlobal: boolean = loanPrices!=undefined && loanPrices.length > 0;
      let withLeaseGlobal: boolean = leasePricings!==undefined && leasePricings.length > 0;
      let withCashGlobal: boolean = salePrices!==undefined && salePrices.length > 0;

            this.marketplacesPricesConfig = campaignMarketplacesDetails.map(detail => ({       
        marketplaceId: detail.marketplaceId,
        availableFinanceModes: detail.availableFinanceModes ? [...detail.availableFinanceModes]: [],
        leaseAvailableChecked: !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease')),
        loanAvailableChecked: !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan')),
        saleAvailableChecked: !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale')),

        thereIsLeaseGlobalInfo: withLeaseGlobal,
        thereIsLoanGlobalInfo: withLoanGlobal,
        thereIsSaleGlobalInfo: withCashGlobal,

        leaseGlobalInfoChecked: withLeaseGlobal 
        && !(detail.pricings!==null && detail.pricings!==undefined && detail.pricings?.length > 0) 
        && (detail.availableFinanceModes!=null && detail.availableFinanceModes!==undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease')),

        loanGlobalInfoChecked: withLoanGlobal 
        && !(detail.loanPrices!==null && detail.loanPrices!==undefined && detail.loanPrices?.length > 0) 
        && (detail.availableFinanceModes!=null && detail.availableFinanceModes!==undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan')),

        saleGlobalInfoChecked: withCashGlobal 
        && !(detail.salePrices!==null && detail.salePrices!==undefined && detail.salePrices?.length > 0) 
        && (detail.availableFinanceModes!=null && detail.availableFinanceModes!==undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale')),

        pricings: (!!detail.pricings && detail.pricings.length > 0) ? detail.pricings : leasePricings,
        loanPrices: (!!detail.loanPrices && detail.loanPrices.length > 0) ? detail.loanPrices : loanPrices,
        salePrices: (!!detail.salePrices && detail.salePrices.length > 0) ? detail.salePrices : salePrices
      }));
    }

    return this.marketplacesPricesConfig;
  }

  setMarketplacePrices(campaignMarketplaceDetailConfig: CampaignMarketplaceDetailConfig): void {
    if (!campaignMarketplaceDetailConfig.marketplaceId)
      throw new Error("No marketplaceId specified to set Marketplace prices.");

    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == campaignMarketplaceDetailConfig.marketplaceId
    );

    if (index == -1)
      this.marketplacesPricesConfig.push(campaignMarketplaceDetailConfig);

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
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

  setSingleLeasePrice(marketplaceId: string, price: PricingDetail): void {

  }

  setSingleLoanPrice(marketplaceId: string, price: PricingDetail): void {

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

  // getAllMarkeplacePrices(): CampaignMarketplaceDetail[] {
  //   return this.marketplacesPricesConfig.map(mk => this.transformMarketplace(mk));
  // }

  getMarkeplacePrices(marketplaceId: string): CampaignMarketplaceModify | undefined {
    const found = this.marketplacesPricesConfig.find(mk => mk.marketplaceId === marketplaceId);
    return found ? this.transformMarketplace(found) : undefined;
  }

  private transformMarketplace(mkc: CampaignMarketplaceDetailConfig): CampaignMarketplaceModify {
    return {
      availableFinanceModes : mkc.availableFinanceModes ? [...mkc.availableFinanceModes] : [],
      pricings: mkc.leaseGlobalInfoChecked || !mkc.pricings ? [] : [...mkc.pricings],
      loanPrices: mkc.loanGlobalInfoChecked || !mkc.loanPrices ? [] : [...mkc.loanPrices],
      salePrices: mkc.saleGlobalInfoChecked || !mkc.salePrices ? [] : [...mkc.salePrices]
    };
  }
}
