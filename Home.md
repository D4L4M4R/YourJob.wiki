De este componente:

import { CampaignMarketplaceDetail, LoanDetail, PricingDetail, SalePriceDetail } from "../../campaign-detail";

export class CampaignMarketplaceDetailConfig {



    private _leasePrices: PricingDetail[] | undefined;
    public get pricings(): PricingDetail[] | undefined {
        return this._leasePrices;
    }
    public set pricings(value: PricingDetail[] | undefined) {
        this._leasePrices = value;
    }

    private _salePrices: SalePriceDetail[] | undefined;
    public get salePrices(): SalePriceDetail[] | undefined {
        return this._salePrices;
    }
    public set salePrices(value: SalePriceDetail[] | undefined) {
        this._salePrices = value;
    }

    private _loanPrices: LoanDetail[] | undefined;
    public get loanPrices(): LoanDetail[] | undefined {
        return this._loanPrices;
    }
    public set loanPrices(value: LoanDetail[] | undefined) {
        this._loanPrices = value;
    }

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
    constructor(detail: CampaignMarketplaceDetail, withLeaseGlobal: boolean, withLoanGlobal: boolean, withCashGlobal: boolean) {
        this._marketplaceId = detail.marketplaceId;
        this.availableFinanceModes = detail.availableFinanceModes ? [...detail.availableFinanceModes] : [];
        this.leaseAvailableChecked = !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease'));
        this.loanAvailableChecked = !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan'));
        this.saleAvailableChecked = !!(detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale'));

        this.thereIsLeaseGlobalInfo = withLeaseGlobal;
        this.thereIsLoanGlobalInfo = withLoanGlobal;
        this.thereIsSaleGlobalInfo = withCashGlobal;

        this.leaseGlobalInfoChecked = withLeaseGlobal
            && !(detail.pricings !== null && detail.pricings !== undefined && detail.pricings?.length > 0)
            && (detail.availableFinanceModes != null && detail.availableFinanceModes !== undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('lease'));

        this.loanGlobalInfoChecked = withLoanGlobal
            && !(detail.loanPrices !== null && detail.loanPrices !== undefined && detail.loanPrices?.length > 0)
            && (detail.availableFinanceModes != null && detail.availableFinanceModes !== undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('loan'));

        this.saleGlobalInfoChecked = withCashGlobal
            && !(detail.salePrices !== null && detail.salePrices !== undefined && detail.salePrices?.length > 0)
            && (detail.availableFinanceModes != null && detail.availableFinanceModes !== undefined && detail.availableFinanceModes?.map(item => item.toLowerCase()).includes('sale'));

        this.pricings = (!!detail.pricings && detail.pricings.length > 0) ? detail.pricings : undefined;
        this.loanPrices = (!!detail.loanPrices && detail.loanPrices.length > 0) ? detail.loanPrices : undefined;
        this._salePrices = (!!detail.salePrices && detail.salePrices.length > 0) ? detail.salePrices : undefined;
    }
    CleanSalePrices() {
        this._salePrices = undefined;
    }
    SetSalePrices(salePrices: SalePriceDetail[]) {
        this._salePrices = [...salePrices];
    }
    CleanLeasePrices() {
        this._leasePrices = undefined;
    }
    SetLeasePrices(leasePrices: PricingDetail[]) {
        this._leasePrices = [...leasePrices];
    }
    CleanLoanPrices() {
        this._loanPrices = undefined;
    }
    SetLoanPrices(loanPrices: LoanDetail[]) {
        this._loanPrices = [...loanPrices];
    }
    //It's available and no global info is used and
    get leasePricingNeeded(): boolean {
        return this.leaseAvailableChecked &&
          ((!this.leaseGlobalInfoChecked && !(this._leasePrices && this._leasePrices.length>0)));
    }
    get loanPricingNeeded(): boolean {
        return this.loanAvailableChecked &&
          ((!this.loanGlobalInfoChecked && !(this._loanPrices && this._loanPrices.length>0)));
    }
    get salePricingNeeded(): boolean {
        return this.saleAvailableChecked &&
          ((!this.saleGlobalInfoChecked && !(this._salePrices && this._salePrices.length>0)));
    }
    get checkSalePricingValid(): boolean {
        return this.saleAvailableChecked && !this.saleGlobalInfoChecked;
    }

    get leaseDisabled(): boolean {
        if (this.leaseAvailableChecked) {
            if (!this.thereIsLeaseGlobalInfo) {
                return false;
            } else {
                if (!this.leaseGlobalInfoChecked) {
                    return false;
                }
            }
        }
        return true;
    }
    get saleDisabled(): boolean {
        if (this.saleAvailableChecked) {
            if (!this.thereIsSaleGlobalInfo) {
                return false;
            } else {
                if (!this.saleGlobalInfoChecked) {
                    return false;
                }
            }
        }
        return true;
    }
    get loanDisabled(): boolean {
        if (this.loanAvailableChecked) {
            if (!this.thereIsLoanGlobalInfo) {
                return false;
            } else {
                if (!this.loanGlobalInfoChecked) {
                    return false;
                }
            }
        }
        return true;
    }

    get customLeasePricings(): PricingDetail[] | undefined {
        if (this.leaseAvailableChecked) {
            if (!this.thereIsLeaseGlobalInfo) {
                return this.pricings;
            } else {
                if (!this.leaseGlobalInfoChecked) {
                    return this.pricings;
                }
            }
        }
        return undefined;
    }
    get customSalePricings(): SalePriceDetail[] | undefined {
        if (this.saleAvailableChecked) {
            if (!this.thereIsSaleGlobalInfo) {
                return this.salePrices;
            } else {
                if (!this.saleGlobalInfoChecked) {
                    return this.salePrices;
                }
            }
        }
        return undefined;
    }
    get customLoanPricings(): LoanDetail[] | undefined {
        if (this.loanAvailableChecked) {
            if (!this.thereIsLoanGlobalInfo) {
                return this.loanPrices;
            } else {
                if (!this.loanGlobalInfoChecked) {
                    return this.loanPrices;
                }
            }
        }
        return undefined;
    }


}

Necesito tests para:
- CleanSalePrices
- SetSalePrices
- CleanLeasePrices
- SetLeasePrices
- CleanLoanPrices
- SetLoanPrices
- leaseDisabled
- saleDisabled
- loanDisabled