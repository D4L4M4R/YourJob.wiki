<div class="d-flex align-items-center justify-content-between m-2">
    <!-- Div con el enlace alineado a la izquierda -->
    <div>
        <a class="text-left btn btn-link"
           [routerLink]="['../pricingsperchannel']">
            Set up pricing customization per channel
        </a>
    </div>

    <!-- Div con los mat-slide-toggle alineados a la derecha -->
    <div class="col-auto text-right">
        <mat-slide-toggle [checked]="includeLeasePrices"
                          [disabled]="mainForm.disabled"
                          (change)="onToggleChangeIncludeLeasePrices($event)">
            Include Lease Prices
        </mat-slide-toggle>
        <mat-slide-toggle [checked]="includeLoanPrices"
                          [disabled]="mainForm.disabled"
                          (change)="onToggleChangeIncludeLoanPrices($event)">
            Include Loan Prices
        </mat-slide-toggle>
        <mat-slide-toggle [checked]="includeSalePrice"
                          [disabled]="mainForm.disabled"
                          (change)="onToggleChangeIncludeSalePrice($event)">
            Include Sale Price
        </mat-slide-toggle>
    </div>
</div>
