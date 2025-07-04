Tengo este componente:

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
  @Output() onSaveItem = new EventEmitter<PricingDetailBase>();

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
    if (this.form?.valid) {
      //Recalculate computed data
      if (this.pricingType == PricingType.sale) {
        if (!this.checkDuplicateSalePricing() && !this.checkDuplicateSaleType() && !this.checkDuplicateSaleId()) {
          const pricingData = this.form.value as SalePriceDetail;

          this.saveItem(pricingData);
        }
        else
          return;
      }
      else {
        if (!this.checkDuplicateLeaseLoanPricing() && !this.checkDuplicateLeaseLoanId()) {
          const pricingData = this.form.value as PricingDetail;

          if (pricingData.monthFee) {
            const vat = this.form.get('vat')?.value;
            pricingData.monthFeeExcludingTaxes = this.getMonthFeeExcludingTaxes(pricingData.monthFee, vat);
          }

          this.saveItem(pricingData);
        }
      }

      this.stopEditing();
    }
    else {
      this.markAllAsTouched();
      console.log(this.form);
    }
  }

  private saveItem(pricingData: PricingDetailBase): void {
    if (this.status === FormStatus.New) {
      this.onSaveItem.next(pricingData);
    }
    else if (this.status === FormStatus.Edit) {
      if (pricingData)
        this.onSaveItem.next(pricingData);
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
          priceExcludingTaxes: actualEditingPricing.priceExcludingTaxes,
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

        this.configureMonthFeeExcludingTaxes();
        this.configureTotalAmountToBePaid();
        this.updateDownPaymentValidation();
      }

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

  checkDuplicateLeaseLoanPricing(): boolean {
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

  checkDuplicateSalePricing(): boolean {
    const price = Number(this.form.get('price')?.value ?? 0);

    const salePricesArray = this.form?.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const duplicated = salePricesArray.controls.some((ctrl, index) => {
      if (index === this.currentIndex) return false;
      return Number(ctrl.get('price')?.value ?? 0) === price;
    });

    if (duplicated) {
      this.openConfirmDialog('A sale with the same price already exists.', 'Ok', false);
    }

    return duplicated;
  }


  checkDuplicateSaleType(): boolean {
    const type = this.form.get('type')?.value;

    const salePricesArray = this.form?.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const duplicated = salePricesArray.controls.some((ctrl, index) => {
      if (index === this.currentIndex) return false;
      return ctrl.get('type')?.value === type;
    });

    if (duplicated) {
      this.openConfirmDialog(`A sale with the same type ${type} already exists.`, 'Ok', false);
    }

    return duplicated;
  }

  checkDuplicateSaleId(): boolean {
    const pricingId = this.form.get('pricingId')?.value?.trim();
    if (!pricingId) return false;

    const salePricesArray = this.form?.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const duplicated = salePricesArray.controls.some((ctrl, index) => {
      if (index === this.currentIndex) return false;
      const otherId = ctrl.get('pricingId')?.value?.trim();
      return otherId === pricingId;
    });

    if (duplicated) {
      this.openConfirmDialog('A sale with the same pricingId already exists.', 'Ok', false);
    }

    return duplicated;
  }

  checkDuplicateLeaseLoanId(): boolean {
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


Y ya tengo estos tests:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { PricingEditComponent } from './pricing-edit.component';
import { PricingDetail } from 'src/app/campaign-modification/campaign-detail';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ReactiveFormsModule, FormBuilder, FormControl, FormGroup } from '@angular/forms';
import { PricingService } from '../../pricing-modification.service';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('CompareItems', () => {
  let component: PricingEditComponent;
  let fixture: ComponentFixture<PricingEditComponent>;
  let fb: FormBuilder;
  let md: MatDialog;
  let ps: PricingService;

  beforeEach(async() => {
    await TestBed.configureTestingModule({
    declarations: [PricingEditComponent],
    imports: [ReactiveFormsModule, MatDialogModule],
    providers: [MatDialog, FormBuilder, PricingService, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
}).compileComponents();
    fb = TestBed.inject(FormBuilder);
    md = TestBed.inject(MatDialog);
    ps = TestBed.inject(PricingService);
  });

  beforeEach(()=> {
    fixture = TestBed.createComponent(PricingEditComponent);
    component = fixture.componentInstance;
    component.form = new FormGroup({monthFee: new FormControl(),vat: new FormControl(),downPayment: new FormControl(),termInMonths: new FormControl()});
    fixture.detectChanges();
  })

  it('should return true for duplicate values', () => {
    const price: PricingDetail={
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 36,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(true);
  });

  it('should return false for downPayment', () => {
    const price: PricingDetail={
      downPayment: 1001,
      yearKms: 15000,
      termInMonths: 36,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for yearKms', () => {
    const price: PricingDetail={
      downPayment: 1000,
      yearKms: 15001,
      termInMonths: 36,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for termInMonths', () => {
    const price: PricingDetail={
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 31,
      annualMileageUnit: 'km',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for annualMileageUnit', () => {
    const price: PricingDetail={
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 39,
      annualMileageUnit: 'miles',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });

  it('should return false for undefined values', () => {
    const price: PricingDetail={
      downPayment: undefined,
      yearKms: undefined,
      termInMonths: undefined,
      annualMileageUnit: undefined,
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined
    };
    const result = component.compareItem(price, 1000, 15000, 36);
    expect(result).toBe(false);
  });
  
  it('should return false for undefined parameters', () => {
    const price: PricingDetail={
      downPayment: 1000,
      yearKms: 15000,
      termInMonths: 36,
      annualMileageUnit: 'miles',
      monthFee: undefined,
      monthFeeExcludingTaxes: undefined,
      debitInterest: undefined,
      effectiveInterest: undefined,
      totalAmountToBePaid: undefined,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: undefined      
    };
    const result = component.compareItem(price, undefined, undefined, undefined);
    expect(result).toBe(false);
  });
});

Me puedes generar tests para las funciones que faltan?