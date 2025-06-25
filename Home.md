export enum PricingType {
    lease,
    loan,
    sale
}

@Input() pricingType!: PricingType;

            <div [ngClass]="!disabled ? 'col-md-12 col-lg-6':''"
                 *ngIf="!disabled">
                @if(pricingType==PricingType.sale) {
                <pm-sale-price [parentForm]="this.saleForm"
                               [disabled]="disabled"></pm-sale-price>
                }
                @else {
                <pm-pricing-edit [vat]="vat"
                                 [mileageUnits]="mileageUnits"
                                 [currency]="currency"
                                 [pricingType]="pricingType"
                                 [disabled]="disabled"
                                 [form]="formControl"
                                 (onAddItem)="addItem()"
                                 (onCancelEdit)="cancelEdit()"
                                 (onSaveItem)="saveItem($event)"></pm-pricing-edit>
                }
            </div>