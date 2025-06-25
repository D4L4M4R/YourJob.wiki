get castedSalePricings(): SalePriceDetail[] {
  return this.pricings as SalePriceDetail[];
}

get castedLeaseLoanPricings(): PricingDetail[] {
  return this.pricings as PricingDetail[];
}


<ng-container *ngIf="pricingType === pricingTypeEnum.sale">
  <ng-container *ngFor="let pricing of castedSalePricings; let i = index">
    <div pricing-list-item
         [pricing]="pricing"
         ...
    ></div>
  </ng-container>
</ng-container>

<ng-container *ngIf="pricingType === pricingTypeEnum.lease || pricingType === pricingTypeEnum.loan">
  <ng-container *ngFor="let pricing of castedLeaseLoanPricings; let i = index">
    <div pricing-list-item
         [pricing]="pricing"
         ...
    ></div>
  </ng-container>
</ng-container>
