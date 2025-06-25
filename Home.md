En un componente tengo esto:

@Input() pricings: PricingDetailBase[] = [];
  @Input() pricingType!: PricingType;

y en el html esto:

<div class="row">
    <ng-container *ngIf="pricings && pricings.length>0">
        <ng-container *ngFor='let pricing of pricingsCasted, let i=index'>
            <div pricing-list-item
                 [pricing]="pricing"
                 [mileageUnits]="mileageUnits"
                 [currency]="currency"
                 [index] = "i"
                 [editing]="i === current_index"
                 [pricingType]="pricingType"
                 (onEditItem)="editItem(i)"
                 (onDeleteItem)="deleteItem(i)"
                 [disabled]="disabled"
                 [ngClass]="!disabled?'col-md-12 col-lg-6':'col-4'"></div>
        </ng-container>
    </ng-container>
    <ng-container *ngIf="!pricings || pricings.length==0">
        <div style="height:350px;"
             class="d-flex justify-content-center align-items-center">
            <h3 class="text-center text-danger fw-bold">
                <i class="bi bi-exclamation-triangle"></i>
                <div>No {{pricingTypeEnum[pricingType]}} pricings found.</div>
            </h3>
        </div>
    </ng-container>
</div>

Cómo lo adapto?