De este componente:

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

Tengo estos tests:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { PricingEditComponent } from './pricing-edit.component';
import { PricingDetail } from 'src/app/campaign-modification/campaign-detail';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ReactiveFormsModule, FormBuilder, FormControl, FormGroup, Validators, FormArray } from '@angular/forms';
import { PricingService } from '../../pricing-modification.service';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { PricingType } from 'src/app/enums/pricingType';

describe('PricingEditComponent', () => {
  let component: PricingEditComponent;
  let fixture: ComponentFixture<PricingEditComponent>;
  let fb: FormBuilder;
  let md: MatDialog;
  let ps: PricingService;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [PricingEditComponent],
      imports: [ReactiveFormsModule, MatDialogModule],
      providers: [MatDialog, FormBuilder, PricingService, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
    }).compileComponents();
    fb = TestBed.inject(FormBuilder);
    md = TestBed.inject(MatDialog);
    ps = TestBed.inject(PricingService);
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(PricingEditComponent);
    component = fixture.componentInstance;
    component.form = new FormGroup({ monthFee: new FormControl(), vat: new FormControl(), downPayment: new FormControl(), termInMonths: new FormControl() });
    fixture.detectChanges();
  })

  it('should return true for duplicate values', () => {
    const price: PricingDetail = {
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
    const price: PricingDetail = {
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
    const price: PricingDetail = {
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
    const price: PricingDetail = {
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
    const price: PricingDetail = {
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
    const price: PricingDetail = {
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
    const price: PricingDetail = {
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

  it('should compare loan items correctly', () => {
    const loanItem = { downPayment: 1000, termInMonths: 24 } as any;
    const result = component.compareLoanItem(loanItem, 1000, undefined, 24);
    expect(result).toBe(true);
  });

  it('should return month fee excluding taxes correctly', () => {
    const result = component['getMonthFeeExcludingTaxes'](121, 0.21);
    expect(result).toBeCloseTo(100, 1);
  });

  it('should return total amount to be paid', () => {
    const result = component['getTotalAmountToBePaid'](100, 12, 200);
    expect(result).toBe(1000);
  });

  it('should return 0 if result of total amount to be paid is negative', () => {
    const result = component['getTotalAmountToBePaid'](100, 2, 300);
    expect(result).toBe(0);
  });

  it('should update down payment validation', () => {
    component.form.get('monthFee')?.setValue(100);
    component.form.get('termInMonths')?.setValue(12);
    component['updateDownPaymentValidation']();
    const validators = component.form.get('downPayment')?.validator?.({} as any);
    expect(validators?.['max']).toBeUndefined();
    expect(component.validateMaxDownPaymentMessage).toBe('1200');
  });

  it('should mark all controls as touched', () => {
    const control = component.form.get('monthFee')!;
    spyOn(control, 'markAsTouched');
    component.markAllAsTouched();
    expect(control.markAsTouched).toHaveBeenCalledWith({ onlySelf: true });
  });

  it('should detect value in master data', () => {
    const result = component['valueIsInMasterData']('km', [{
      value: 'km', code: '1',
      field: undefined,
      tenant: undefined,
      id: undefined
    }]);
    expect(result).toBe(true);
  });

  it('should return false if value not in master data', () => {
    const result = component['valueIsInMasterData']('miles', [{
      value: 'km', code: '1',
      field: undefined,
      tenant: undefined,
      id: undefined
    }]);
    expect(result).toBe(false);
  });

  it('should reset the form when stopEditing is called', () => {
    const spy = spyOn(component.form, 'reset');
    component['stopEditing']();
    expect(spy).toHaveBeenCalled();
  });

  it('should call onSaveItem with pricingData if status is New', () => {
    component.status = FormStatus.New;
    const pricingData = { price: 100 } as any;
    spyOn(component.onSaveItem, 'next');
    component['saveItem'](pricingData);
    expect(component.onSaveItem.next).toHaveBeenCalledWith(pricingData);
  });

  it('should call onSaveItem with pricingData if status is Edit', () => {
    component.status = FormStatus.Edit;
    const pricingData = { price: 200 } as any;
    spyOn(component.onSaveItem, 'next');
    component['saveItem'](pricingData);
    expect(component.onSaveItem.next).toHaveBeenCalledWith(pricingData);
  });

  it('should detect duplicated sale ID', () => {
    const formArray = fb.array([
      fb.group({ pricingId: ['123'] }),
      fb.group({ pricingId: ['456'] }),
    ]);
    component.form = fb.group({ pricingId: ['123'] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: formArray }));
    const result = component.checkDuplicateSaleId();
    expect(result).toBe(true);
  });

  it('should not detect duplicated sale ID when no match', () => {
    const formArray = fb.array([
      fb.group({ pricingId: ['123'] }),
      fb.group({ pricingId: ['456'] }),
    ]);
    component.form = fb.group({ pricingId: ['789'] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: formArray }));
    const result = component.checkDuplicateSaleId();
    expect(result).toBe(false);
  });

  it('should emit onAddItem when no item is being edited', () => {
    spyOn(component.onAddItem, 'next');
    component.currentEditingItemId = '';
    component.onPricingAdding();
    expect(component.onAddItem.next).toHaveBeenCalledWith(null);
  });

  it('should emit onAddItem after confirmation when item is being edited', () => {
    spyOn(component.onAddItem, 'next');
    spyOn(component as any, 'openConfirmDialog').and.returnValue({ subscribe: (cb: any) => cb(true) } as any);
    component.currentEditingItemId = 'some-id';
    component.onPricingAdding();
    expect(component.onAddItem.next).toHaveBeenCalledWith(null);
  });

  it('should save valid sale pricing and stop editing', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 10,
      downPayment: 0,
      termInMonths: 12
    };
    spyOn(component, 'checkDuplicateSalePricing').and.returnValue(false);
    spyOn(component, 'checkDuplicateSaleType').and.returnValue(false);
    spyOn(component, 'checkDuplicateSaleId').and.returnValue(false);
    spyOn(component as any, 'saveItem');
    spyOn(component as any, 'stopEditing');

    component.status = 0;
    component.pricingType = PricingType.sale;
    component.form.setValue(formValue);
    component.savePricing();

    expect(component.form?.valid).toBeTrue();
    expect((component as any).saveItem).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });

  it('should not save if form is invalid', () => {
    spyOn(component, 'markAllAsTouched');
    component.form = new FormGroup({ price: new FormControl(null, Validators.required) });
    component.savePricing();
    expect(component.markAllAsTouched).toHaveBeenCalled();
  });

  
  it('should return early if duplicate lease/loan pricing is detected', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 100,
      downPayment: 0,
      termInMonths: 12
    };
    component.status = FormStatus.New;
    component.pricingType = PricingType.sale;

    spyOn(component, 'checkDuplicateSalePricing').and.returnValue(true);
    spyOn(component, 'checkDuplicateSaleType').and.returnValue(false);
    const saveSpy = spyOn(component as any, 'saveItem');
    const stopSpy = spyOn(component as any, 'stopEditing');

    component.form.setValue(formValue);
    component.savePricing();

    expect(component.form?.valid).toBeTrue();
    expect(saveSpy).not.toHaveBeenCalled();
    expect(stopSpy).not.toHaveBeenCalled();
  });

  it('should calculate monthFeeExcludingTaxes and save item for lease pricing', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 121,
      downPayment: 0,
      termInMonths: 12
    };

    const expectedMonthFeeExcludingTaxes = 100;

    component.status = FormStatus.New;
    component.pricingType = PricingType.lease;

    spyOn(component, 'checkDuplicateLeaseLoanPricing').and.returnValue(false);
    spyOn(component, 'checkDuplicateLeaseLoanId').and.returnValue(false);
    const saveSpy = spyOn(component as any, 'saveItem');
    const stopSpy = spyOn(component as any, 'stopEditing');

    component.form = fb.group({
      vat: [formValue.vat],
      monthFee: [formValue.monthFee],
      downPayment: [formValue.downPayment],
      termInMonths: [formValue.termInMonths]
    });

    component.savePricing();

    expect(saveSpy).toHaveBeenCalled();
    const savedData = saveSpy.calls.mostRecent().args[0] as PricingDetail;
    expect(savedData.monthFeeExcludingTaxes).toBeCloseTo(expectedMonthFeeExcludingTaxes, 1);
    expect(stopSpy).toHaveBeenCalled();
  });

  it('should emit onCancelEdit if form is not dirty', () => {
    spyOn(component.onCancelEdit, 'next');
    spyOn(component as any, 'stopEditing');
    component.form.markAsPristine();
    component.cancel();
    expect(component.onCancelEdit.next).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });

  it('should emit onCancelEdit after confirm if form is dirty', () => {
    spyOn(component.onCancelEdit, 'next');
    spyOn(component as any, 'stopEditing');
    spyOn(component as any, 'openConfirmDialog').and.returnValue({ subscribe: (cb: any) => cb(true) } as any);
    component.form.markAsDirty();
    component.cancel();
    expect(component.onCancelEdit.next).toHaveBeenCalled();
    expect((component as any).stopEditing).toHaveBeenCalled();
  });

  it('should return current pricing from form', () => {
    const dummyArray = fb.array([fb.group({ pricingId: '1' })]);
    component.form = fb.group({}); // necesita tener parent
    component.form.setParent(fb.group({ lease: dummyArray }));
    const result = (component as any).currentPricings;
    expect(Array.isArray(result)).toBeTrue();
  });

  it('should return current loan pricing from form', () => {
    const dummyArray = fb.array([fb.group({ pricingId: '1' })]);
    component.form = fb.group({});
    component.form.setParent(fb.group({ loan: dummyArray }));
    const result = (component as any).currentLoanPricings;
    expect(Array.isArray(result)).toBeTrue();
  });

  it('should extract pricing details from FormArray', () => {
    const array = fb.array([
      fb.group({ pricingId: ['123'], monthFee: [100] }),
      fb.group({ pricingId: ['456'], monthFee: [200] })
    ]);
    const result = (component as any).extractPricingDetail(array);
    expect(result.length).toBe(2);
  });

  it('should extract loan pricing details from FormArray', () => {
    const array = fb.array([
      fb.group({ pricingId: ['aaa'], debitInterest: [3.5] }),
      fb.group({ pricingId: ['bbb'], debitInterest: [2.0] })
    ]);
    const result = (component as any).extractLoanPricingDetail(array);
    expect(result.length).toBe(2);
  });

  it('should detect duplicate lease or loan pricing', () => {
    component.pricingType = 0;
    component['currentIndex'] = -1;
    component.form = fb.group({
      downPayment: [1000],
      yearKms: [15000],
      termInMonths: [36]
    });
    const leaseArray = fb.array([
      fb.group({ downPayment: [1000], yearKms: [15000], termInMonths: [36] })
    ]);
    const loanArray = fb.array([]);
    component.form.setParent(fb.group({ lease: leaseArray, loan: loanArray }));
    const result = component.checkDuplicateLeaseLoanPricing();
    expect(result).toBe(true);
  });

  it('should detect duplicate sale pricing', () => {
    const array = fb.array([
      fb.group({ price: [120] }),
      fb.group({ price: [130] })
    ]);
    component.form = fb.group({ price: [120] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: array }));
    const result = component.checkDuplicateSalePricing();
    expect(result).toBe(true);
  });

  it('should detect duplicate sale type', () => {
    const array = fb.array([
      fb.group({ type: ['b2b'] }),
      fb.group({ type: ['b2c'] })
    ]);
    component.form = fb.group({ type: ['b2b'] });
    component['currentIndex'] = 1;
    component.form.setParent(fb.group({ sale: array }));
    const result = component.checkDuplicateSaleType();
    expect(result).toBe(true);
  });

  it('should detect duplicate lease/loan ID', () => {
    const pricingId = 'DUPLICATE-ID';
    component.pricingType = 0;
    component['currentIndex'] = 1;
    component.form = fb.group({ pricingId: [pricingId] });

    const leaseArray = fb.array([
      fb.group({ pricingId: [pricingId] })
    ]);
    const loanArray = fb.array([]);
    const parent = fb.group({ lease: leaseArray, loan: loanArray, sale: fb.group({ pricingId: [pricingId] }) });
    component.form.setParent(parent);

    const result = component.checkDuplicateLeaseLoanId();
    expect(result).toBe(true);
  });

  it('should return false in checkDuplicateLeaseLoanPricing when pricingType is not Lease or Loan', () => {
    component.pricingType = PricingType.sale;
    component.form = new FormGroup({
      sale: new FormArray([])
    });

    const result = component['checkDuplicateLeaseLoanPricing']();
    expect(result).toBeFalse();
  });

});

Y necesito cubrir los métodos initializeData, checkDuplicateLeaseLoanPricing (el if (this.pricingType == PricingType.loan)), checkDuplicateLeaseLoanId (el if (this.pricingType == PricingType.loan)) y el subscribe this.sub = this.pricingService.editingPricingIdAction$.subscribe