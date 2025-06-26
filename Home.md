Claro, es que en el html cuando es lease o loan se comprueban los repetidos, por eso no llama a savePricing si los datos están repetidos:

<ng-container *ngIf="status !== formStatus.Read">
    <div class="d-flex justify-content-center mt-4">
        <div class="row">
            <mat-card appearance="outlined">
                <mat-card-header>
                    <mat-card-title>
                        <h3>
                            <span *ngIf="status == formStatus.New">Adding new pricing</span>
                            <span *ngIf="status === formStatus.Edit">Editing pricing</span>
                        </h3>
                    </mat-card-title>
                </mat-card-header>
                <mat-card-content>
                    <div class="wrapper mt-3">
                        <form [formGroup]="form">
                            @if(pricingType==PricingType.sale){
                            <pm-sale-price [parentForm]="form"
                                           [disabled]="disabled"></pm-sale-price>
                            }
                            @else{
                            <div class="row">
                                <div class="col-auto">
                                    <label>Pricing Id *</label>
                                    <input type="text"
                                           class="form-control"
                                           formControlName="pricingId"
                                           [ngClass]="{
                                                'is-invalid':
                                                (form.get('pricingId')?.touched ||
                                                    form.get('pricingId')?.dirty) &&
                                                !form.get('pricingId')?.valid
                                            }" />
                                    <span class="invalid-feedback">
                                        <span>* Required</span>
                                    </span>
                                    <span class="text-danger"
                                          *ngIf="(form.get('pricingId')?.touched ||
                                        form.get('pricingId')?.dirty) && checkDuplicateLeaseLoanId()">
                                        * Pricing Id must be unique
                                    </span>
                                </div>
                                <div class="col-auto"
                                     title="VAT included in the campaign globally">
                                    <label>VAT</label>
                                    <div class="input-group">
                                        <input type="number"
                                               class="form-control numeric-control"
                                               min="0"
                                               max="1"
                                               step=".01"
                                               formControlName="vat">
                                        <span class="input-group-text">%</span>
                                    </div>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-auto">
                                    <label>Down payment</label>
                                    <input type="number"
                                           min="0"
                                           class="form-control numeric-control"
                                           class="form-control"
                                           formControlName="downPayment"
                                           [ngClass]="{
                                                    'is-invalid':
                                                    (form.get('downPayment')?.touched ||
                                                        form.get('downPayment')?.dirty) &&
                                                    !form.get('downPayment')?.valid
                                                }" />
                                    <span class="invalid-feedback">
                                        <span>* Min: 0, Max: {{validateMaxDownPaymentMessage}}</span>
                                    </span>
                                </div>
                                <div class="col-auto">
                                    <label>Term in months *</label>
                                    <input type="number"
                                           [matAutocomplete]="tm"
                                           class="form-control numeric-control"
                                           min="0"
                                           formControlName="termInMonths"
                                           [ngClass]="{
                                                        'is-invalid':
                                                        (form.get('termInMonths')?.touched ||
                                                            form.get('termInMonths')?.dirty) &&
                                                        !form.get('termInMonths')?.valid
                                                    }" />
                                    <mat-autocomplete #tm="matAutocomplete">
                                        <mat-option *ngFor="let option of termsInMonthsSuggestion"
                                                    [value]="option"
                                                    class="autocomplete-option">
                                            {{option}}
                                        </mat-option>
                                    </mat-autocomplete>
                                    <span class="invalid-feedback">
                                        <span>* Required</span>
                                    </span>
                                </div>
                                <div class="col-auto"
                                     *ngIf="pricingType == PricingType.lease">
                                    <label>Annual Mileage *</label>
                                    <input type="number"
                                           [matAutocomplete]="am"
                                           class="form-control numeric-control"
                                           min="0"
                                           formControlName="yearKms"
                                           [ngClass]="{
                                                        'is-invalid':
                                                        (form.get('yearKms')?.touched ||
                                                            form.get('yearKms')?.dirty) &&
                                                        !form.get('yearKms')?.valid
                                                    }" />
                                    <mat-autocomplete #am="matAutocomplete">
                                        <mat-option *ngFor="let option of annualMileageSuggestion"
                                                    [value]="option"
                                                    class="autocomplete-option">
                                            {{option}}
                                        </mat-option>
                                    </mat-autocomplete>
                                    <span class="invalid-feedback">
                                        <span>* Required</span>
                                    </span>
                                </div>
                                <div class="col-auto"
                                     *ngIf="pricingType == PricingType.lease">
                                    <label>Unit *</label>
                                    <select formControlName="annualMileageUnit"
                                            class="form-control"
                                            [ngClass]="{
                                                        'is-invalid':
                                                        (form.get('annualMileageUnit')?.touched ||
                                                            form.get('annualMileageUnit')?.dirty) &&
                                                        !form.get('annualMileageUnit')?.valid
                                                    }">
                                        <option *ngFor="let md of mileageUnits"
                                                [value]="md.value">
                                            {{ md.value }}
                                        </option>
                                    </select>
                                    <span class="invalid-feedback">
                                        <span>* Required</span>
                                    </span>
                                </div>
                                <ng-container *ngIf="
                                                    ((form.get('downPayment')?.touched || form.get('downPayment')?.dirty) 
                                                    || (form.get('termInMonths')?.touched || form.get('termInMonths')?.dirty) 
                                                    || (form.get('yearKms')?.touched || form.get('yearKms')?.dirty))
                                                    && checkDuplicateLeaseLoanPricing()">
                                    <div class="text-danger">
                                        <span>
                                            * Combination of <span class="fw-bolder">[Down payment/Term in months{{
                                                pricingType == PricingType.lease ? '/Annual Mileage' : '' }}]</span>
                                            must be unique
                                        </span>
                                    </div>
                                </ng-container>
                            </div>

                            <ng-container *ngIf="pricingType == PricingType.lease">
                                <div class="mt-2 mb-2">
                                    <mat-divider></mat-divider>
                                </div>
                                <div class="row">
                                    <div class="col-12">
                                        <mat-card appearance="outlined">
                                            <mat-card-header>
                                                <mat-card-subtitle>
                                                    <h4>Mileage</h4>
                                                </mat-card-subtitle>
                                            </mat-card-header>
                                            <mat-card-content>
                                                <div class="row">
                                                    <div class="col-12">
                                                        <div class="row">
                                                            <div class="col-4">
                                                                <label>Excess mileage rate</label>
                                                                <div class="input-group">
                                                                    <input type="text"
                                                                           class="form-control numeric-control"
                                                                           formControlName="excessMileageRate" />
                                                                </div>
                                                            </div>
                                                            <div class="col-4">
                                                                <label>Under mileage rate</label>
                                                                <div class="input-group">
                                                                    <input type="text"
                                                                           class="form-control numeric-control"
                                                                           formControlName="underMileageRate" />
                                                                </div>
                                                            </div>
                                                        </div>
                                                    </div>
                                                </div>
                                            </mat-card-content>
                                        </mat-card>
                                    </div>
                                </div>
                            </ng-container>

                            <div class="mt-2 mb-2">
                                <mat-divider></mat-divider>
                            </div>
                            <div class="row">
                                <div class="col-md-12 col-lg-6">
                                    <mat-card appearance="outlined">
                                        <mat-card-header>
                                            <mat-card-subtitle>
                                                <h4>Month fee</h4>
                                            </mat-card-subtitle>
                                        </mat-card-header>
                                        <mat-card-content>
                                            <div class="row">
                                                <div class="col-12">
                                                    <div class="row">
                                                        <div class="col-6">
                                                            <label>Month Fee *</label>
                                                            <input type="number"
                                                                   class="form-control numeric-control"
                                                                   min="0"
                                                                   formControlName="monthFee"
                                                                   [ngClass]="{
                                                                                'is-invalid':
                                                                                (form.get('monthFee')?.touched ||
                                                                                    form.get('monthFee')?.dirty) &&
                                                                                !form.get('monthFee')?.valid
                                                                            }" />
                                                            <span class="invalid-feedback">
                                                                <span>* Required</span>
                                                            </span>
                                                        </div>
                                                        <div class="col-6">
                                                            <label>Excluding taxes</label>
                                                            <input type="number"
                                                                   class="form-control numeric-control"
                                                                   formControlName="monthFeeExcludingTaxes" />
                                                            <span class="form-text">
                                                                {{suggestMonthFeeExcludingTaxes}}
                                                            </span>
                                                        </div>
                                                    </div>
                                                </div>
                                            </div>
                                        </mat-card-content>
                                    </mat-card>
                                </div>

                                <div class="col-md-12 col-lg-6">
                                    <mat-card appearance="outlined">
                                        <mat-card-header>
                                            <mat-card-subtitle>
                                                <h4>Interests</h4>
                                            </mat-card-subtitle>
                                        </mat-card-header>
                                        <mat-card-content>
                                            <div class="row">
                                                <div class="col-12">
                                                    <div class="row">
                                                        <div class="col-6">
                                                            <label>Debit<span *ngIf="pricingType == PricingType.loan">
                                                                    *</span></label>
                                                            <div class="input-group">
                                                                <input type="text"
                                                                       class="form-control numeric-control"
                                                                       formControlName="debitInterest"
                                                                       [ngClass]="{
                                                                                'is-invalid':
                                                                                (form.get('debitInterest')?.touched ||
                                                                                    form.get('debitInterest')?.dirty) &&
                                                                                !form.get('debitInterest')?.valid
                                                                            }" />
                                                                <span class="invalid-feedback">
                                                                    <span>* Required</span>
                                                                </span>
                                                            </div>
                                                        </div>
                                                        <div class="col-6">
                                                            <label>Effective<span
                                                                      *ngIf="pricingType == PricingType.loan">
                                                                    *</span></label>
                                                            <div class="input-group">
                                                                <input type="text"
                                                                       class="form-control numeric-control"
                                                                       formControlName="effectiveInterest"
                                                                       [ngClass]="{
                                                                                'is-invalid':
                                                                                (form.get('effectiveInterest')?.touched ||
                                                                                    form.get('effectiveInterest')?.dirty) &&
                                                                                !form.get('effectiveInterest')?.valid
                                                                            }" />
                                                                <span class="invalid-feedback">
                                                                    <span>* Required</span>
                                                                </span>
                                                            </div>
                                                        </div>
                                                    </div>
                                                </div>
                                            </div>
                                        </mat-card-content>
                                    </mat-card>
                                </div>
                            </div>
                            <div class="mt-2 mb-2">
                                <mat-divider></mat-divider>
                            </div>
                            <div class="row d-flex justify-content-end">
                                <div class="col-auto">
                                    <label>Total amount to be paid</label>
                                    <div class="totalAmounToBePaid">
                                        <input type="text"
                                               class="form-control numeric-control"
                                               formControlName="totalAmountToBePaid" />
                                    </div>
                                    <span class="form-text totalAmounToBePaid">
                                        {{suggestTotalAmountToBePaid}}
                                    </span>
                                </div>
                            </div>
                            }
                            <div class="row mt-2 text-right">
                                <div class="col-12">
                                    <button class="btn btn-outline-danger mr-3"
                                            [disabled]="disabled"
                                            (click)="cancel()">
                                        Cancel
                                    </button>

                                    <button class="btn btn-secondary"
                                            title="Add to the list"
                                            [disabled]="disabled"
                                            (click)="savePricing()">
                                        {{(this.status === formStatus.New) ? "Add to the list": "Save Changes"}}
                                    </button>
                                </div>
                            </div>
                        </form>
                    </div>
                </mat-card-content>
            </mat-card>
        </div>
    </div>
</ng-container>

<ng-container *ngIf="!((this.status !== formStatus.Read))">
    <div style="max-height:350px;height: 100%;"
         class="d-flex justify-content-center align-items-center">
        <h3 class="text-center">
            <div><a (click)="onPricingAdding()"
                   [ngClass]="{'disabled-link': disabled}"
                   class="btn btn-link-in-text">Add</a> or edit a pricing.</div>
            <div>The data to modify will appear here.</div>
        </h3>
    </div>
</ng-container>


El problema es que cuando es de tipo sale se muestra llamando a su componente así:

                            <pm-sale-price [parentForm]="form"
                                           [disabled]="disabled"></pm-sale-price>

Y este es su html:

<form [formGroup]="parentForm">
    <ng-container>
        <div class="row">
            <div class="col-auto">
                <div class="row">
                    <div class="col-auto">
                        <label>Pricing Id *</label>
                        <input type="text"
                               class="form-control"
                               formControlName="pricingId"
                               [ngClass]="{
                        'is-invalid':
                        (!disabled && parentForm.get('pricingId')?.touched ||
                            parentForm.get('pricingId')?.dirty) &&
                        !parentForm.get('pricingId')?.valid
                    }" />
                        <span class="invalid-feedback">
                            <span>* Required</span>
                        </span>
                        <ng-container *ngIf="checkDuplicateId()">
                            <div class="text-danger">
                                <span>
                                    * Pricing Id must be unique between prices
                                </span>
                            </div>
                        </ng-container>
                    </div>
                    <div class="col-auto"
                         title="VAT included in the campaign globally">
                        <label>VAT</label>
                        <div class="input-group">
                            <input type="number"
                                   class="form-control numeric-control"
                                   min="0"
                                   step=".01"
                                   formControlName="vat">
                        </div>
                    </div>
                </div>

                <div class="mt-2 mb-2">
                    <mat-divider></mat-divider>
                </div>

                <div class="row">
                    <div class="col-auto">
                        <div class="row">
                            <div class="col-auto">
                                <label>Price *</label>
                                <input type="number"
                                       class="form-control numeric-control"
                                       min="0"
                                       formControlName="price"
                                       [ngClass]="{
                                        'is-invalid':
                                        (!disabled && parentForm.get('price')?.touched ||
                                            parentForm.get('price')?.dirty) &&
                                        !parentForm.get('price')?.valid
                                    }" />
                                <span class="invalid-feedback">
                                    <span>* Required</span>
                                </span>
                            </div>
                            <div class="col-auto">
                                <label>Excluding taxes</label>
                                <input type="number"
                                       class="form-control numeric-control"
                                       formControlName="priceExcludingTaxes" />
                                <span id="priceExcludingTaxesHelp"
                                      class="form-text">
                                    {{suggestMonthFeeExcludingTaxes}}
                                </span>
                            </div>
                        </div>
                    </div>
                    <div class="col-auto">
                        <label>Type</label>
                        <select formControlName="type"
                                class="form-control"
                                [ngClass]="{
                                        'is-invalid':
                                        (!disabled && parentForm.get('type')?.touched ||
                                            parentForm.get('type')?.dirty) &&
                                        !parentForm.get('type')?.valid
                                    }">
                            <option *ngFor="let type of saleTypeOptions" [value]="type.value">
                                {{ type.label }}
                            </option>
                        </select>
                    </div>
                </div>
            </div>
        </div>
    </ng-container>
</form>


Cómo lo puedo hacer para que haga el mismo comportamiento que en lease y loan?