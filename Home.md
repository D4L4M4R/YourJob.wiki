Tengo este componente que es el que se encarga de rellenar o editar los datos de los precios. Ya está modificado para que coja los cambios del SalePriceDetail:

import { Component, EventEmitter, Input, OnChanges, OnDestroy, OnInit, Output, SimpleChanges } from '@angular/core';
import { PricingService } from '../../pricing-modification.service';
import { FormArray, FormBuilder, FormControl, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { ComponentBase } from 'src/app/core/componentBase';
import { Observable, Subscription } from 'rxjs';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { MasterData } from 'src/app/masterData/masterData';
import { EditingPricingData, FormStatusByType, LoanDetail, PricingDetail, PricingDetailBase, SalePriceDetail } from '../../../campaign-detail';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { PricingType } from 'src/app/enums/pricingType';

@Component({
  selector: 'pm-pricing-edit',
  templateUrl: './pricing-edit.component.html',
  styleUrls: ['./pricing-edit.component.css']
})
export class PricingEditComponent extends ComponentBase implements OnInit, OnDestroy {
  @Input() vat: number = 0; //%
  @Input() currency: string = "EUR";
  @Input() mileageUnits: MasterData[] = [];
  @Input() pricingType!: PricingType;
  @Input() disabled: boolean = false;
  @Input() form!: FormGroup;

  @Output() onAddItem = new EventEmitter();
  @Output() onCancelEdit = new EventEmitter();
  @Output() onSaveItem = new EventEmitter<PricingDetail>();

  PricingType = PricingType;
  editingPricing: PricingDetailBase | undefined;

  currencyTranslated: string = this.currency === "EUR" ? "€" : this.currency;
  termsInMonthsSuggestion: string[] = ["12", "24", "36", "48"];
  annualMileageSuggestion: string[] = ["5000", "10000", "15000", "20000"];
  validateMaxDownPaymentMessage: string = "";
  suggestTotalAmountToBePaid: string = "";
  suggestMonthFeeExcludingTaxes: string = "";
  currentEditingItemId: string = "";

  private sub: Subscription | undefined;
  private sub2: Subscription | undefined;
  private sub3: Subscription | undefined;
  private sub4: Subscription | undefined;
  private sub5: Subscription | undefined;
  private sub6: Subscription | undefined;
  status: FormStatus = FormStatus.Read;
  formStatus = FormStatus;
  currentIndex: number = -1;
  constructor(dialog: MatDialog, private fb: FormBuilder, private pricingService: PricingService) {
    super(dialog);
  }

  ngOnInit(): void {
    this.sub2 = this.form.get("monthFee")?.valueChanges.subscribe(() => {
      this.configureMonthFeeExcludingTaxes();
      this.configureTotalAmountToBePaid();
      this.updateDownPaymentValidation();
    });

    this.sub6 = this.form.get("vat")?.valueChanges.subscribe(() => {
      this.configureMonthFeeExcludingTaxes();
    });

    this.sub3 = this.form.get('downPayment')?.valueChanges.subscribe(() => this.configureTotalAmountToBePaid());
    this.sub4 = this.form.get('termInMonths')?.valueChanges.subscribe(() => {
      this.configureTotalAmountToBePaid();
      this.updateDownPaymentValidation();
    });

    this.sub = this.pricingService.editingPricingIdAction$.subscribe(
      (data: EditingPricingData) => {
        if (data.type === this.pricingType) {
          this.currentIndex = data.index;
          this.editingPricing = data.data;
          this.initializeData();
        }
      }
    );
    this.sub5 = this.pricingService.formStatusAction$.subscribe(
      (data: FormStatusByType) => {
        if (data.type === this.pricingType)
          this.status = data.formStatus;
      }
    );


    this.initializeData();
    if (this.disabled) {
      this.form.disable()
    }
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
    if (this.sub4)
      this.sub4.unsubscribe();
    if (this.sub5)
      this.sub5.unsubscribe();
    if (this.sub6)
      this.sub6.unsubscribe();
  }

  onPricingAdding() {
    if (this.currentEditingItemId) {
      this.openConfirmDialog('There is a price under edition. Discard changes and add new price?', "Add new price").subscribe((response) => {
        if (response) {
          this.onAddItem.next(null);
        }
      });
    }
    else {
      this.onAddItem.next(null);
    }
  }

  savePricing(): void {
    if (this.form?.valid && !this.checkDuplicatePricing() && !this.checkDuplicateId()) {
      //Recalculate computed data
      const pricingData: PricingDetail = this.form.value;
      if (pricingData.monthFee) {
        const vat = this.form.get('vat')?.value;
        pricingData.monthFeeExcludingTaxes = this.getMonthFeeExcludingTaxes(pricingData.monthFee, vat);
      }

      if (this.status === FormStatus.New) {
        this.onSaveItem.next(pricingData);
      }
      else if (this.status === FormStatus.Edit) {
        if (pricingData)
          this.onSaveItem.next(pricingData);
      }

      this.stopEditing();
    }
    else {
      this.markAllAsTouched();
      console.log(this.form);
    }
  }

  markAllAsTouched() {
    if (this.form) {
      Object.keys(this.form.controls).forEach(field => {
        const control = this.form.get(field);
        control?.markAsTouched({ onlySelf: true });
      });
    }
  }

  cancel(): void {
    if (this.form.dirty) {
      this.openConfirmDialog('If you cancel, the changes will lost. Are you sure?', "Continue").subscribe((response) => {
        if (response) {
          this.stopEditing();
          this.onCancelEdit.next(null);
        }
      });
    }
    else {
      this.stopEditing();
      this.onCancelEdit.next(null);
    }
  }

  private initializeData(): void {

    if (this.pricingType == PricingType.loan) {
      this.form.get('debitInterest')?.clearValidators();
      this.form.get('debitInterest')?.setValidators([Validators.required]);

      this.form.get('effectiveInterest')?.clearValidators();
      this.form.get('effectiveInterest')?.setValidators([Validators.required]);

      this.form.get('annualMileageUnit')?.clearValidators();
      this.form.get('yearKms')?.clearValidators();

      this.form.updateValueAndValidity();
    }

    if (this.status === FormStatus.Edit && this.editingPricing) {
      if (this.pricingType == PricingType.sale) {
        const actualEditingPricing = this.editingPricing as SalePriceDetail;

        this.form.patchValue({
          pricingId: actualEditingPricing.pricingId,
          price: actualEditingPricing.price,
          priceExcludingTaxes : actualEditingPricing.priceExcludingTaxes,
          type: actualEditingPricing.type,
          vat: this.vat
        });
      }
      else {
        const actualEditingPricing = this.editingPricing as PricingDetail;

        let annualMileageValue = this.valueIsInMasterData(actualEditingPricing.annualMileageUnit, this.mileageUnits) ? actualEditingPricing.annualMileageUnit : null;
        this.form.patchValue({
          pricingId: actualEditingPricing.pricingId,
          annualMileageUnit: annualMileageValue,
          yearKms: actualEditingPricing.yearKms,
          termInMonths: actualEditingPricing.termInMonths,
          monthFee: actualEditingPricing.monthFee,
          monthFeeExcludingTaxes: actualEditingPricing.monthFeeExcludingTaxes,
          debitInterest: actualEditingPricing.debitInterest,
          effectiveInterest: actualEditingPricing.effectiveInterest,
          totalAmountToBePaid: actualEditingPricing.totalAmountToBePaid,
          excessMileageRate: actualEditingPricing.excessMileageRate,
          underMileageRate: actualEditingPricing.underMileageRate,
          serviceRates: actualEditingPricing.serviceRates,
          downPayment: actualEditingPricing.downPayment,
          vat: this.vat
        });
      }

      this.configureMonthFeeExcludingTaxes();
      this.configureTotalAmountToBePaid();
      this.updateDownPaymentValidation();
    }
  }

  private stopEditing(): void {
    this.form.reset();
  }

  private configureMonthFeeExcludingTaxes(): void {
    const monthFee = this.form.get('monthFee')?.value;
    const vat = this.form.get('vat')?.value;
    const monthFeeExcludingTaxes = this.getMonthFeeExcludingTaxes(monthFee, vat);

    this.suggestMonthFeeExcludingTaxes = `* Suggestion: ${monthFeeExcludingTaxes} *`;
  }

  private getMonthFeeExcludingTaxes(monthFee: number, vat: number): number {
    console.log(monthFee);
    console.log(vat);

    const monthFeeExcludingTaxes = monthFee ? monthFee / (1 + vat) : 0;
    const monthFeeExcludingTaxesRounded = parseFloat(monthFeeExcludingTaxes.toFixed(2));

    return monthFeeExcludingTaxesRounded;
  }

  private configureTotalAmountToBePaid(): void {
    const monthFee = this.form.get('monthFee')?.value;
    const termInMonths = this.form.get('termInMonths')?.value;
    const downPayment = this.form.get('downPayment')?.value;
    const totalAmountToBePaid = this.getTotalAmountToBePaid(monthFee, termInMonths, downPayment);

    this.suggestTotalAmountToBePaid = `* Suggestion: ${totalAmountToBePaid} *`;
  }

  private getTotalAmountToBePaid(monthFee: number, termInMonths: number, downPayment: number): number {
    const totalAmountToBePaid = (monthFee && termInMonths)
      ? ((monthFee * termInMonths) - downPayment)
      : 0;
    const totalAmountToBePaidRounded = parseFloat(totalAmountToBePaid.toFixed(2));

    return totalAmountToBePaidRounded > 0 ? totalAmountToBePaidRounded : 0;
  }

  private updateDownPaymentValidation(): void {
    const monthFee = this.form.get('monthFee')?.value;
    const termInMonths: number = this.form.get('termInMonths')?.value;
    const maxDownPayment = monthFee * termInMonths;

    this.form.get('downPayment')?.clearValidators();
    this.form.get('downPayment')?.setValidators([Validators.min(0), Validators.max(maxDownPayment)]);
    this.form.updateValueAndValidity();

    this.validateMaxDownPaymentMessage = maxDownPayment.toString();
  }

  compareItem(price: PricingDetail, downPayment: number | undefined, yearKms: number | undefined, termInMonths: number | undefined): boolean {
    return (price.downPayment ?? 0) === downPayment &&
      (price.yearKms ?? 0) === yearKms &&
      (price.termInMonths ?? 0) === termInMonths;
  }
  compareLoanItem(price: LoanDetail, downPayment: number | undefined, yearKms: number | undefined, termInMonths: number | undefined): boolean {
    return (price.downPayment ?? 0) === downPayment &&
      (price.termInMonths ?? 0) === termInMonths;
  }
  private get currentPricings(): PricingDetail[] {
    let salePrices: PricingDetail[] = [];
    let leasePrices = this.form!.parent!.get('lease') as FormArray;
    let pricingDetails = this.extractPricingDetail(leasePrices);
    return [...pricingDetails];
  }
  private get currentLoanPricings(): LoanDetail[] {
    let loanPrices = this.form!.parent!.get('loan') as FormArray;
    let pricingDetailsLoan = this.extractLoanPricingDetail(loanPrices);
    return [...pricingDetailsLoan];
  }
  private extractPricingDetail(formArray: FormArray): PricingDetail[] {
    return (formArray.value as PricingDetail[]);
  }
  private extractLoanPricingDetail(formArray: FormArray): LoanDetail[] {
    return (formArray.value as LoanDetail[]);
  }
  checkDuplicatePricing(): boolean {
    const downPayment: number | undefined = Number(this.form.get('downPayment')?.value ?? 0);
    const yearKms: number | undefined = Number(this.form.get('yearKms')?.value ?? 0);
    const termInMonths: number | undefined = Number(this.form.get('termInMonths')?.value ?? 0);
    if (this.pricingType == PricingType.lease) {
      let duplicatedLoan = this.currentLoanPricings.some((pricingDetail: LoanDetail, _) => {
        return this.compareLoanItem(pricingDetail, downPayment, yearKms, termInMonths);
      });
      let duplicatedLease = this.currentPricings.some((pricingDetail: PricingDetail, index) => {
        return (index !== this.currentIndex && this.compareItem(pricingDetail, downPayment, yearKms, termInMonths));
      });
      return duplicatedLease || duplicatedLoan;
    }
    else if (this.pricingType == PricingType.loan) {
      let duplicatedLease = this.currentPricings.some((pricingDetail: PricingDetail, _) => {
        return this.compareItem(pricingDetail, downPayment, yearKms, termInMonths);
      });
      let duplicatedLoan = this.currentLoanPricings.some((pricingDetail: LoanDetail, index) => {
        return (index !== this.currentIndex && this.compareLoanItem(pricingDetail, downPayment, yearKms, termInMonths));
      });
      return duplicatedLease || duplicatedLoan;
    }
    else
      return false;

  }
  checkDuplicateId(): boolean {
    let salePriceString: string = '';
    let salePrice = this.form!.parent?.get('sale')?.get('pricingId');
    if (salePrice && salePrice.value) {
      salePriceString = salePrice.value;
    }
    const pricingId: string = this.form.get('pricingId')?.value;
    if (this.pricingType == PricingType.lease) {
      let duplicatedOther = this.currentLoanPricings.some((pricingDetail: LoanDetail, index) => {
        return (pricingDetail.pricingId === pricingId);
      });
      let duplicated = this.currentPricings.some((pricingDetail: PricingDetail, index) => {
        return (index !== this.currentIndex && pricingDetail.pricingId === pricingId);
      });
      return duplicated || duplicatedOther || pricingId === salePriceString;
    }
    else if (this.pricingType == PricingType.loan) {
      let duplicatedOther = this.currentPricings.some((pricingDetail: PricingDetail, index) => {
        return (pricingDetail.pricingId === pricingId);
      });
      let duplicated = this.currentLoanPricings.some((pricingDetail: LoanDetail, index) => {
        return (index !== this.currentIndex && pricingDetail.pricingId === pricingId);
      });
      return duplicated || duplicatedOther || pricingId === salePriceString;
    } else {
      return false;
    }
  }

  private openConfirmDialog(message: string, textButtonAccept: string, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

  private valueIsInMasterData(value: string | undefined, masterDataValues: MasterData[]): boolean {
    if (masterDataValues) {
      return masterDataValues.some(unit => {
        return unit.value == value;
      });
    }

    return false;
  }
}


Este es su html:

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
                                        form.get('pricingId')?.dirty) && checkDuplicateId()">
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
                                                    && checkDuplicatePricing()">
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

Ya carga todos los datos, salvo el combo con el type. Por qué?