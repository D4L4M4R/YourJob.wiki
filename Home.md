Ahora necesito lo mismo para este:

import { Component, Inject } from '@angular/core';
import { MatDialog, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { PricingsForGridVM } from './Pricing';
import { PricingListService } from './pricingList.service';

@Component({
    templateUrl: './dialogPricingList.component.html',
})

export class DialogPricingListComponent {

    salePrices: PricingsForGridVM = new PricingsForGridVM(0, []);
    orders: string[] = ['months', 'down payment', 'price', 'kms'];
    orderSelected: number = 0;
    leasingPricing: PricingsForGridVM = new PricingsForGridVM(0, []);
    constructor(@Inject(MAT_DIALOG_DATA) public data: PricingsForGridVM, public dialog: MatDialog, private pricingsListService: PricingListService) {
        this.leasingPricing = { ...data, Pricings: data.Pricings.filter(p => p.FinanceMode === 'leasing') };
        this.salePrices = { ...data, Pricings: data.Pricings.filter(p => p.FinanceMode === 'cash') };
        this.btnSortClick();
    }
    currentOrder: string = "months";
    itemOrder: string = "";
    btnSortClick() {       
        this.itemOrder = this.orders[this.orderSelected];

        switch (this.itemOrder) {
            case 'months':
                this.leasingPricing.Pricings = this.leasingPricing.Pricings.sort((a, b) => {
                    let calendarA = +(a.Calendar.replace("N/A", "0").replace(" month", ""));
                    let calendarB = +(b.Calendar.replace("N/A", "0").replace(" month", ""));
                    if (calendarA <= calendarB)
                        return -1;
                    if (calendarA > calendarB)
                        return 1;
                    return 0;
                });
                break;

            case 'down payment':
                this.leasingPricing.Pricings = this.leasingPricing.Pricings.sort((a, b) => {
                    if (a.DownPayment <= b.DownPayment)
                        return -1;
                    if (a.DownPayment > b.DownPayment)
                        return 1;
                    return 0;
                });
                break;

            case 'price':
                this.leasingPricing.Pricings = this.leasingPricing.Pricings.sort((a, b) => {
                    let priceA = +(a.Price.replace(" N/A", "").replace("N/A", "0").replace("+", ""));
                    let priceB = +(b.Price.replace(" N/A", "").replace("N/A", "0").replace("+", ""));
                    if (priceA <= priceB)
                        return -1;
                    if (priceA > priceB)
                        return 1;
                    return 0;
                });
                break;

            case 'kms':
                this.leasingPricing.Pricings = this.leasingPricing.Pricings.sort((a, b) => {
                    if (a.YearKms <= b.YearKms)
                        return -1;
                    if (a.YearKms > b.YearKms)
                        return 1;
                    return 0;
                });
                break;
        }
        this.currentOrder = this.itemOrder;
        this.orderSelected = this.orderSelected + 1;
        if (this.orderSelected == this.orders.length)
            this.orderSelected = 0;
    }
}

Me lo preparas con el describe y el beforeEach?