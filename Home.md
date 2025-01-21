Tengo este servicio en Angular:

import { Injectable } from '@angular/core';
import { Observable, Subject } from 'rxjs';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';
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
    if (campaignMarketplacesDetails)
      this.marketplacesPricesConfig = campaignMarketplacesDetails.map(detail => ({
        ...detail,

        leaseAvailableChecked: !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease')),
        loanAvailableChecked: !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan')),
        saleAvailableChecked: !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale')),

        thereIsLeaseGlobalInfo: !!leasePricings && leasePricings.length > 0,
        thereIsLoanGlobalInfo: !!loanPrices && loanPrices.length > 0,
        thereIsSaleGlobalInfo: !!salePrices && salePrices.length > 0,

        leaseGlobalInfoChecked: (!detail.pricings || detail.pricings.length == 0),
        loanGlobalInfoChecked: (!detail.loanPrices || detail.loanPrices.length == 0),
        saleGlobalInfoChecked: (!detail.salePrices || detail.salePrices.length == 0),

        pricings: (!!detail.pricings && detail.pricings.length > 0) ? detail.pricings : leasePricings,
        loanPrices: (!!detail.loanPrices && detail.loanPrices.length > 0) ? detail.loanPrices : loanPrices,
        salePrices: (!!detail.salePrices && detail.salePrices.length > 0) ? detail.salePrices : salePrices
      }));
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

  getAllMarkeplacePrices(): CampaignMarketplaceDetail[] {
    return this.marketplacesPricesConfig.map(mk => this.transformMarketplace(mk));
  }

  getMarkeplacePrices(marketplaceId: string): CampaignMarketplaceDetail | undefined {
    const found = this.marketplacesPricesConfig.find(mk => mk.marketplaceId === marketplaceId);
    return found ? this.transformMarketplace(found) : undefined;
  }

  private transformMarketplace(mkc: CampaignMarketplaceDetailConfig): CampaignMarketplaceDetail {
    return {
      ...mkc,
      pricings: mkc.leaseGlobalInfoChecked ? [] : mkc.pricings,
      loanPrices: mkc.loanGlobalInfoChecked ? [] : mkc.loanPrices,
      salePrices: mkc.saleGlobalInfoChecked ? [] : mkc.salePrices
    };
  }
}



Que usa estas entidades:

export class CampaignMarketplaceDetailConfig extends CampaignMarketplaceDetail {
    thereIsLeaseGlobalInfo: boolean = false
    thereIsLoanGlobalInfo: boolean = false
    thereIsSaleGlobalInfo: boolean = false
    leaseAvailableChecked: boolean = false
    loanAvailableChecked: boolean = false
    saleAvailableChecked: boolean = false
    leaseGlobalInfoChecked: boolean = true
    loanGlobalInfoChecked: boolean = true
    saleGlobalInfoChecked: boolean = true
}

export class CampaignMarketplaceDetail {
  marketplaceId: string | undefined
  status: string | undefined
  publicationDate: any | undefined
  cancelDate: any | undefined
  errorDetail: string | undefined
  externalId: any | undefined
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: any[] | undefined
  availableFinanceModes: string[] | undefined
}

export class SalePriceDetail {
  pricingId: string | undefined
  price: number | undefined
  priceExcludingTaxes: any | undefined
}

export class PricingDetail {
  annualMileageUnit: string | undefined
  yearKms: number | undefined
  termInMonths: number | undefined
  monthFee: number | undefined
  monthFeeExcludingTaxes: any | undefined
  debitInterest: string | undefined
  effectiveInterest: string | undefined
  totalAmountToBePaid: string | undefined
  excessMileageRate: string | undefined
  underMileageRate: string | undefined
  serviceRates: any[] | undefined
  pricingId: string | undefined
  downPayment: number | undefined
  type: PricingType | undefined
}

Teniendo en cuenta estas relaciones:
- pricings / availableFinanceModes con valor 'lease' / leaseGlobalInfoChecked
- loanPrices / availableFinanceModes con valor 'loan' / loanGlobalInfoChecked
- salePrices / availableFinanceModes con valor 'sale' / saleGlobalInfoChecked
Necesito hacer los siguientes tests en los que previamente he inicializado las variables que le voy a pasar al método setAllMarketplacePrices y voy a comprobar en cada test los datos devueltos por la función getMarkeplacePrices:

1. Si campaignMarketplacesDetails.availableFinanceModes está vacío, getMarkeplacePrices tiene que devolver pricings, loanPrices y salePrices vacíos
2. Si campaignMarketplacesDetails.availableFinanceModes tiene uno de estos valores ('lease', 'loan', 'sale') pero leaseGlobalInfoChecked, loanGlobalInfoChecked y saleGlobalInfoChecked están a true, getMarkeplacePrices tiene que devolver pricings, loanPrices y salePrices vacíos
3. Si campaignMarketplacesDetails.availableFinanceModes tiene uno de estos valores ('lease', 'loan', 'sale') y leaseGlobalInfoChecked, loanGlobalInfoChecked o saleGlobalInfoChecked está a false, getMarkeplacePrices tiene que devolver pricings, loanPrices o salePrices con datos. El que corresponda.