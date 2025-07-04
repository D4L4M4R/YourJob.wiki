import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { map, switchMap, catchError, Subject, tap } from 'rxjs';
import { OmegaServiceBase } from 'src/app/core/omegaServiceBase.service';
import { GridPricingHttp, PricingListCriteria, PricingsForGridHttp, PricingsForGridVM, PricingVM } from './Pricing';
import { environment } from 'src/environments/environment';

@Injectable({
    providedIn: 'root'
})
export class PricingListService extends OmegaServiceBase {

    constructor(private http: HttpClient) {
        super();
    }

    private pricingListCriteriaSubject = new Subject<PricingListCriteria>();
    pricingListCriteriaAction$ = this.pricingListCriteriaSubject.asObservable();

    pricingList$ = this.pricingListCriteriaAction$
        .pipe
        (
            tap(() => console.log('next?')),
            switchMap(pricingListCriteria => {
                console.log('inside pipe');
                return this.http.get<PricingsForGridHttp>(`${environment.omegaConsoleAPIUrl}Campaigns/` + pricingListCriteria.Id + "/Pricings/", { observe: 'response' })
                    .pipe(
                        map((response) =>
                        ({
                            Id: response.body?.id,
                            Pricings: fillPrices(response.body?.pricings),

                        } as PricingsForGridVM)),
                        catchError(err => this.handleHttpErrorDeclarative(err)))
            })
        );

    criteriaChanged(pricingListCriteria: PricingListCriteria): void {
        this.pricingListCriteriaSubject.next(pricingListCriteria);
    }
}

function fillPrices(Pricings: GridPricingHttp[] | undefined): PricingVM[] {
    let result: PricingVM[] = [];

    Pricings!.forEach(element => {
        let item: PricingVM = new PricingVM(element.pricingId, 0, element.mileageUnit, 0, 0, element.currency, element.financeMode, 0);

        //PriceMonth
        let curr = "€";
        if (element.currency != "EUR")
            curr = element.currency
        item.PriceMonth = element.monthFee?.toString() + curr;

        //Price
        let minMonthFee: number = 999999999999999;
        Pricings!.forEach(element => {
            if (element.monthFee != undefined && element.monthFee < minMonthFee)
                minMonthFee = element.monthFee
        });
        curr = "N/A";
        if (element.currency != "EUR")
            curr = "€"
        if (element.monthFee != undefined && element.monthFee - minMonthFee > 0)
            item.Price = "+" + (element.monthFee! - minMonthFee) + " " + curr;
        else
            item.Price = curr;

        //Calendar
        item.Calendar = "N/A";
        if (element.termInMonths != undefined)
            item.Calendar = element.termInMonths.toString() + " month";

        //Car
        item.Car = "N/A";
        if (element.yearKms != undefined)
            item.Car = element.yearKms.toString() + " " + element.mileageUnit;

        //Flag
        curr = "€";
        if (element.currency != "EUR")
            curr = element.currency
        item.Flag = "N/A";
        if (element.downPayment != undefined)
            item.Flag = element.downPayment.toString() + " " + curr;

        result.push(item);
    });
    console.log(result);
    return result;
}

