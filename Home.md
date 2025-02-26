import { tap } from 'rxjs/operators';

canDeactivate(): Observable<boolean> {
    if (this.mainForm.dirty && !this.mainForm.disabled) {
        return this.openGenericConfirmDialog(
            'Some changes are detected, if you leave you will lose them. ¿Do you want to continue?', 
            null, 
            false
        ).pipe(
            tap((result: boolean) => {
                if (result) {
                    this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
                    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
                }
            })
        );
    }
    return of(true).pipe(
        tap(() => {
            this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
            this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
        })
    );
}

