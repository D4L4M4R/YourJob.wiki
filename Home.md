Vale, necesito hacer tests para este componente:

import { Component, Input, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { FormArray, FormGroup } from '@angular/forms';
import { Subscription } from 'rxjs';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { PricingTypesOptions } from 'src/app/enums/enumPricingTypes';

@Component({
  selector: 'pm-sale-price',
  templateUrl: './sale-price.component.html',
  styleUrls: ['./sale-price.component.css']
})
export class SalePriceComponent implements OnInit, OnDestroy, OnChanges {
  private sub: Subscription | undefined;
  private sub2: Subscription | undefined;
  private formSubscription: Subscription | undefined;

  @Input() parentForm!: FormGroup;
  @Input() disabled: boolean = false;

  suggestMonthFeeExcludingTaxes: string = '';
  saleTypeOptions = PricingTypesOptions;
  constructor(private campaignModificationFormStatusService: CampaignModificationFormStatusService) {

  }

  ngOnInit(): void {
    this.sub = this.parentForm.get("price")?.valueChanges.subscribe(() => {
      this.configureMonthFeeExcludingTaxes();
    });
    this.sub2 = this.parentForm.get("vat")?.valueChanges.subscribe(() => {
      this.configureMonthFeeExcludingTaxes();
    });

    this.formSubscription = this.parentForm.valueChanges.subscribe((formValues) => {
      this.markAsTouched();
      if (this.parentForm.valid) {
        this.campaignModificationFormStatusService.setFormStatuses(TabType.SalePrices, this.parentForm.dirty);
      }
    });

    this.prepareForm(this.disabled);
  }
  
  private get currentPricingId(): string[] {
    let leasePrices = this.parentForm.parent?.get('lease');
    let loanPrices = this.parentForm.parent?.get('loan');
    let pricings: string[] = [];
    let pricings2: string[] = [];
    if (leasePrices) {
      pricings = this.extractPricingIds((leasePrices as FormArray));
    }
    if (loanPrices) {
      pricings2 = this.extractPricingIds((loanPrices as FormArray));
    }
    return [...pricings, ...pricings2];
  }

  private extractPricingIds(formArray: FormArray): string[] {
    return formArray.controls.map(c => c.get('pricingId')?.value);
  }

  checkDuplicateId(): boolean {
    const pricingId: string = this.parentForm.get('pricingId')?.value;
    return (this.currentPricingId && this.currentPricingId.some(price => {
      return price === pricingId;
    }));
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['disabled']) {
      this.prepareForm(changes['disabled'].currentValue);
    }
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.formSubscription)
      this.formSubscription.unsubscribe();
  }

  markAsTouched() {
    this.parentForm.markAllAsTouched();
  }

  private prepareForm(disable: boolean): void {
    if (disable) {
      this.parentForm.disable();

      Object.keys(this.parentForm.controls).forEach(controlName => {
        this.parentForm.get(controlName)?.setErrors(null);
      });
    }
    else {
      this.parentForm.enable();
    }
  }

  private configureMonthFeeExcludingTaxes(): void {
    const monthFee = this.parentForm.get('price')?.value;
    const monthFeeExcludingTaxes = this.getMonthFeeExcludingTaxes(monthFee);

    this.suggestMonthFeeExcludingTaxes = `* Suggestion: ${monthFeeExcludingTaxes} *`;
  }

  private getMonthFeeExcludingTaxes(monthFee: number): number {
    const vat = this.parentForm.get('vat')?.value;
    const monthFeeExcludingTaxes = monthFee ? (monthFee / (1 + vat)) : 0;
    const monthFeeExcludingTaxesRounded = parseFloat(monthFeeExcludingTaxes.toFixed(2));

    return monthFeeExcludingTaxesRounded;
  }
}



y este es su html:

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