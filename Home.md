<div class="row d-flex justify-content-end m-2 text-right">
    <!-- <a class="" [routerLink]="['/pricingsperchannel']" [queryParams]="{idsPlateNumber: item.id}"></a> -->
    
    <a class="text-left btn btn-link"
       [routerLink]="['../pricingsperchannel']">
        Set up pricing customization per channel
    </a>
</div>

<div class="row d-flex justify-content-end m-2 text-right">
    <div class="col-auto"
         *ngIf="!mainForm.disabled">
        <mat-slide-toggle [checked]="includeLeasePrices"
                          [disabled]="mainForm.disabled"
                          (change)="onToggleChangeIncludeLeasePrices($event)">Include Lease
            Prices</mat-slide-toggle>
        <mat-slide-toggle [checked]="includeLoanPrices"
                          [disabled]="mainForm.disabled"
                          (change)="onToggleChangeIncludeLoanPrices($event)">Include Loan
            Prices</mat-slide-toggle>
        <mat-slide-toggle [checked]="includeSalePrice"
                          [disabled]="mainForm.disabled"
                          (change)="onToggleChangeIncludeSalePrice($event)">Include Sale
            Price</mat-slide-toggle>
    </div>
</div>