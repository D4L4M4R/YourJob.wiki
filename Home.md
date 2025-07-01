import { Component, EventEmitter, Input, Output } from '@angular/core';
import { PricingDetail, PricingDetailBase, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';

@Component({
    selector: '[pricing-list-item]',
    templateUrl: './pricing-list-item.component.html',
    styleUrls: ['./pricing-list-item.component.css']
})

export class PricingListItemComponent {
    @Input() pricing!: PricingDetailBase;
    @Input() currency: string = "EUR";
    @Input() editing: boolean = false;
    @Input() index: number = -1;
    @Input() pricingType!: PricingType;
    @Input() mileageUnits!: MasterData[];
    @Input() disabled: boolean = false;

    @Output() onEditItem = new EventEmitter();
    @Output() onDeleteItem = new EventEmitter();

    currencyTranslated: string = this.currency === "EUR" ? "€" : this.currency;

    PricingType = PricingType;

    percentageTranslated(value: string | undefined): boolean {
        if (value && value !== '' && value?.includes('%'))
            return true;
        return false;
    }

    editPricing() {
        this.onEditItem.emit(this.index);
    }

    deletePricing() {
        this.onDeleteItem.emit(this.index);
    }

    getSalePrice(): SalePriceDetail {
        return this.pricing as SalePriceDetail;
    }

    getPricingDetail(): PricingDetail {
        return this.pricing as PricingDetail;
    }

    getMileageUnitTextToShow(): string {
        if (this.pricingType == PricingType.lease || PricingType.loan) {
            const price = this.getPricingDetail();

            if (price.annualMileageUnit && price.annualMileageUnit.length > 0) {
                if (this.mileageUnitIsInMasterData(price.annualMileageUnit))
                    return price.annualMileageUnit;
                else
                    //Return the value anyway
                    return price.annualMileageUnit;
            }
        }
        return '-';
    }

    private mileageUnitIsInMasterData(annualMileageUnit: string): boolean {
        if (this.mileageUnits) {
            return this.mileageUnits.some(unit => {
                return unit.code == annualMileageUnit;
            });
        }

        return false;
    }
}