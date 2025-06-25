Este es el componente que carga los datos de los precios:

import { Component, ElementRef, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { CampaignModificationGlobalSectionBase } from '../../campaign-modification-sections/campaign-modification-global-section-base';
import { CampaignDetail, CarDetail, I18NitemDetail, LoanDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';
import { MasterData } from 'src/app/masterData/masterData';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { AuthService } from 'src/app/core/auth.service';
import { PricingService } from '../pricing-modification.service';
import { CampaignModificationService } from '../../campaign-modification.service';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { CampaignModificationMapperService } from '../../campaign-modification-mapper.service';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';
import { Observable } from 'rxjs';
import { FieldType } from 'src/app/enums/enumFieldType';
import { PricingType } from 'src/app/enums/pricingType';
import { CanComponentDeactivate } from '../../campaign-modification-sections/secondary-data.guard';
import { decimalValidator } from 'src/app/shared/validators/decimal-validator';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { BreadcrumbService } from 'src/app/shared/breadcrumb/breadcrumbService';

@Component({
  selector: 'pm-pricing-global-data',
  templateUrl: './pricing-global-data.component.html',
  styleUrls: ['./pricing-global-data.component.css']
})
export class PricingGlobalDataComponent extends CampaignModificationGlobalSectionBase implements OnInit, OnDestroy, CanComponentDeactivate {
  protected override initForm(): void {
    throw new Error('Method not implemented.');
  }

  @ViewChild('salePriceDiv') salePriceDiv!: ElementRef;

  PricingType = PricingType;

  panelLeasePrices: boolean = true;
  panelLoanPrices: boolean = true;
  panelSalePrice: boolean = true;

  //HEADER
  carData: CarDetail | undefined;
  carI18: I18NitemDetail | undefined;
  correctCampaignStatus: boolean = false;

  campaignDetail!: CampaignDetail;
  mileageUnits: MasterData[] = [];

  includeSalePrices: boolean = false;
  includeLeasePrices: boolean = true;
  includeLoanPrices: boolean = true;

  mainForm!: FormGroup;
  disabled = false

  constructor(private pricingService: PricingService,
    private fb: FormBuilder,
    authService: AuthService,
    campaignModificationService: CampaignModificationService,
    campaignModificationFormStatusService: CampaignModificationFormStatusService,
    campaignModificationMapperService: CampaignModificationMapperService,
    datePipe: DatePipe,
    route: ActivatedRoute,
    dialog: MatDialog
  ) {
    super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, datePipe, TabType.Images, 2, authService);

  }

  override ngOnInit(): void {
    super.ngOnInit();
    if (!this.hasModificationPermission()) {
      this.disabled = true;
    }

  }

  protected override onSubmit(): boolean {
    let saleValid = (this.includeSalePrices && this.saleForm.valid) || !this.includeSalePrices;
    let leaseValid = (this.includeLeasePrices && this.leaseForm.value as PricingDetail[] && (this.leaseForm.value as PricingDetail[]).length > 0) || !this.includeLeasePrices;
    let loanValid = (this.includeLoanPrices && this.loanForm.value as PricingDetail[] && (this.loanForm.value as PricingDetail[]).length > 0) || !this.includeLoanPrices;
    if (saleValid && leaseValid && loanValid) {
      if (!this.checkAtLeastOne()) {
        this.openDialog('Review the data and include at least one price of a type');
        return false;
      } else {
        if (this.campaignDetailResolved?.campaignModificationEntity) {
          let pricings = this.includeLeasePrices ? this.leaseForm.value as PricingDetail[] : null;
          let pricingsLoan = this.includeLoanPrices ? this.loanForm.value as PricingDetail[] : null;
          this.campaignDetailResolved.campaignModificationEntity.leasingPrices = pricings ? [...pricings] : undefined;
          this.campaignDetailResolved.campaignModificationEntity.loanPrices = pricingsLoan ? [...pricingsLoan] : undefined;
          let saleFormValue = { ...this.saleForm.value } as SalePriceDetail;
          let saleAux = this.includeSalePrices ? [saleFormValue] : [];
          this.campaignDetailResolved.campaignModificationEntity.salePrices = saleAux;
        }
        this.markPristine();
        return true;
      }
    }
    else {
      this.openDialog('In you switch to include a type of price, please make sure you include the data correctly');
    }

    this.mainForm.markAllAsTouched();

    return false;
  }

  checkAtLeastOne(): boolean {
    let withSale = (this.includeSalePrices && this.saleForm.valid);
    let withLease = (this.includeLeasePrices && this.leaseForm.value as PricingDetail[] && (this.leaseForm.value as PricingDetail[]).length > 0);
    let withLoan = (this.includeLoanPrices && this.loanForm.value as PricingDetail[] && (this.loanForm.value as PricingDetail[]).length > 0);
    return withSale || withLease || withLoan;
  }

  protected loadInitialInformation(): void {
    this.mainForm = this.fb.group({
      lease: this.fb.array([]),
      loan: this.fb.array([]),
      sale: this.fb.array([]),

      leaseForm: this.fb.group({
        annualMileageUnit: [null, [Validators.required]],
        yearKms: [null, [Validators.required]],
        termInMonths: [null, [Validators.required]],
        monthFee: [null, [Validators.required, decimalValidator(false)]],
        monthFeeExcludingTaxes: [null],
        debitInterest: [null],
        effectiveInterest: [null],
        totalAmountToBePaid: [null],
        excessMileageRate: [null],
        underMileageRate: [null],
        serviceRates: [[]],
        pricingId: [null, [Validators.required]],
        downPayment: [null],
        vat: [null],
      }),
      loanForm: this.fb.group({
        annualMileageUnit: [null, [Validators.required]],
        yearKms: [null, [Validators.required]],
        termInMonths: [null, [Validators.required]],
        monthFee: [null, [Validators.required, decimalValidator(false)]],
        monthFeeExcludingTaxes: [null],
        debitInterest: [null],
        effectiveInterest: [null],
        totalAmountToBePaid: [null],
        excessMileageRate: [null],
        underMileageRate: [null],
        serviceRates: [[]],
        pricingId: [null, [Validators.required]],
        downPayment: [null],
        vat: [null],
      }),
      saleForm: this.fb.group({
        pricingId: [null, [Validators.required]],
        price: [null, [Validators.required]],
        priceExcludingTaxes: [null],
        vat: [null],
        type: [null]
      }),
    });

    if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail) {
      this.campaignDetail = this.campaignDetailResolved.campaignDetail;

      this.correctCampaignStatus = this.campaignDetail?.campaignStatus === "Published"
        && this.campaignDetail.campaignMarketplaces?.find(p => p.status !== "Published") === undefined
        && !this.campaignDetail?.sold;

      if (this.campaignDetail && this.campaignDetail.i18NItems) {
        this.carI18 = this.campaignDetail?.i18NItems[0];
        this.carData = this.carI18.car;
      }

      if (this.campaignDetailResolved?.masterData) {
        let masterData = this.campaignDetailResolved?.masterData;
        let myMasterData = masterData[TabType.Metadata];
        this.mileageUnits = myMasterData.filter(p => p.field === FieldType[FieldType.mileage_unit_of_measure]);
      }

      if (this.campaignDetailResolved && this.campaignDetailResolved?.campaignModificationEntity) {
        this.campaignDetailResolved.campaignModificationEntity.salePrices = [
          {
            price: 112000,
            pricingId: "10",
            type: "B2C",
            priceExcludingTaxes: 110000
          },
          {
            price: 39000,
            pricingId: "18",
            type: "B2B",
            priceExcludingTaxes: 37200
          }
        ];
      }

      this.initSaleData();
      this.initLoanData();
      this.initLeaseData();
    }
  }

  private initSaleData() {
    if (this.campaignDetailResolved) {
      let pricings = this.campaignDetailResolved.campaignModificationEntity?.salePrices;

      console.log(pricings);

      if (pricings && pricings.length > 0) {
        pricings.forEach(price => {
          this.addFASaleData(price, this.saleForm);
        });
        this.includeSalePrices = true;
      }
      else {
        this.leaseForm.reset();
        this.includeSalePrices = false;
      }
    }
  }

  private initLeaseData() {
    if (this.campaignDetailResolved) {
      let pricings = this.campaignDetailResolved.campaignModificationEntity?.leasingPrices;
      if (pricings && pricings.length > 0) {
        pricings.forEach(price => {
          this.addFAData(price, this.leaseForm);
        });
        this.includeLeasePrices = true;
      }
      else {
        this.leaseForm.reset();
        this.includeLeasePrices = false;
      }
    }
  }

  private initLoanData() {
    if (this.campaignDetailResolved) {
      let pricingsLoan = this.campaignDetailResolved.campaignModificationEntity?.loanPrices;

      if (pricingsLoan && pricingsLoan.length > 0) {
        pricingsLoan.forEach(price => {
          this.addFALoanData(price, this.loanForm);
        });
        this.includeLoanPrices = true;
      }
      else {
        this.loanForm.reset();
        this.includeLoanPrices = false;
      }
    }
  }

  private addFALoanData(price: LoanDetail, formArray: FormArray) {
    formArray.push(this.fb.group({
      annualMileageUnit: undefined,
      yearKms: undefined,
      termInMonths: price.termInMonths,
      monthFee: price.monthFee,
      monthFeeExcludingTaxes: price.monthFeeExcludingTaxes,
      debitInterest: price.debitInterest,
      effectiveInterest: price.effectiveInterest,
      totalAmountToBePaid: price.totalAmountToBePaid,
      excessMileageRate: undefined,
      underMileageRate: undefined,
      serviceRates: undefined,
      pricingId: price.pricingId,
      downPayment: price.downPayment,
    }))
  }

  private addFAData(price: PricingDetail, formArray: FormArray) {
    formArray.push(this.fb.group({
      annualMileageUnit: price.annualMileageUnit,
      yearKms: price.yearKms,
      termInMonths: price.termInMonths,
      monthFee: price.monthFee,
      monthFeeExcludingTaxes: price.monthFeeExcludingTaxes,
      debitInterest: price.debitInterest,
      effectiveInterest: price.effectiveInterest,
      totalAmountToBePaid: price.totalAmountToBePaid,
      excessMileageRate: price.excessMileageRate,
      underMileageRate: price.underMileageRate,
      serviceRates: price.serviceRates,
      pricingId: price.pricingId,
      downPayment: price.downPayment,
    }))
  }

  private addFASaleData(salePrice: SalePriceDetail, formArray: FormArray) {
    formArray.push(this.fb.group({
      pricingId: salePrice.pricingId,
      price: salePrice.price,
      priceExcludingTaxes: salePrice.priceExcludingTaxes,
      vat: [null], //???
      type: [null] //??? --> B2C/B2B
    }))
  }

  get loanForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.loan]) as FormArray;
  }

  get leaseForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.lease]) as FormArray;
  }

  get saleForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.sale]) as FormArray;
  }

  canDeactivate(): Observable<boolean> {
    let validLease = this.includeLeasePrices ? this.leaseForm.value as PricingDetail[] && (this.leaseForm.value as PricingDetail[]).length > 0 : true;
    let validLoan = this.includeLoanPrices ? this.loanForm.value as PricingDetail[] && (this.loanForm.value as PricingDetail[]).length > 0 : true;
    let validSale = this.includeSalePrices ? this.saleForm.value as SalePriceDetail[] && (this.saleForm.value as SalePriceDetail[]).length > 0 : true;
    return this.canDeactivateBase(validLease && validLoan && validSale, !this.disabled);
  }

  protected markPristine() {
    this.mainForm.markAsPristine();
  }

  onToggleChangeIncludeSalePrices(event: any) {
    if (!event.checked) {
      this.sub2 = this.openGenericConfirmDialog('If you unckeck this option, all prices will be removed and no sale prices will be sent to the campaign. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
        if (response) {
          this.includeSalePrices = false;
          this.saleForm.reset();
          this.saleForm.clear();
          this.campaignModificationFormStatusService.setFormStatuses(TabType.SalePrices, true);
          this.pricingService.setFormStatus(FormStatus.Read, PricingType.sale);
          this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: PricingType.sale });
          return;
        }
        else {
          event.source.checked = true;
        }
      });
    }
    else {
      this.includeSalePrices = true;
    }
  }

  onToggleChangeIncludeLeasePrices(event: any) {
    if (!event.checked) {
      this.sub2 = this.openGenericConfirmDialog('If you unckeck this option, all prices will be removed and no lease prices will be sent to the campaign. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
        if (response) {
          this.includeLeasePrices = false;
          this.leaseForm.reset();
          this.leaseForm.clear();
          this.campaignModificationFormStatusService.setFormStatuses(TabType.LeasingPrices, true);
          this.pricingService.setFormStatus(FormStatus.Read, PricingType.lease);
          this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: PricingType.lease });
          return;
        }
        else {
          event.source.checked = true;
        }
      });
    }
    else {
      this.includeLeasePrices = true;
    }
  }

  onToggleChangeIncludeLoanPrices(event: any) {
    if (!event.checked) {
      this.sub2 = this.openGenericConfirmDialog('If you unckeck this option, all prices will be removed and no loan prices will be sent to the campaign. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
        if (response) {
          this.includeLoanPrices = false;
          this.loanForm.reset();
          this.loanForm.clear();
          this.campaignModificationFormStatusService.setFormStatuses(TabType.LoanPrices, true);
          this.pricingService.setFormStatus(FormStatus.Read, PricingType.loan);
          this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: PricingType.loan });
          return;
        }
        else {
          event.source.checked = true;
        }
      });
    }
    else {
      this.includeLoanPrices = true;
    }
  }
}

Este componente PricingOrchestratorComponent contiene a PricingListComponent:

import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ComponentBase } from 'src/app/core/componentBase';
import { PricingService } from '../pricing-modification.service';
import { PricingType } from 'src/app/enums/pricingType';
import { EditingPricingData, FormStatusByType, PricingDetail } from '../../campaign-detail';
import { MasterData } from 'src/app/masterData/masterData';
import { FormArray, FormBuilder, FormControl, FormGroup } from '@angular/forms';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';

@Component({
  selector: 'pm-pricing-orchestrator',
  templateUrl: './pricing-orchestrator.component.html',
  styleUrls: ['./pricing-orchestrator.component.css']
})
export class PricingOrchestratorComponent extends ComponentBase implements OnInit, OnDestroy {
  @Input() pricingType!: PricingType;
  @Input() vat: number = 0; //%
  @Input() mileageUnits: MasterData[] = [];
  @Input() currency: string = "EUR";
  @Input() form!: FormGroup;
  @Input() disabled: boolean = false;

  private sub1: Subscription | undefined;
  private sub2: Subscription | undefined;
  private formSubscription: Subscription | undefined;

  status: FormStatus = FormStatus.Read;
  currentIndex: number = -1;

  constructor(private pricingService: PricingService,
    dialog: MatDialog,
    private campaignModificationFormStatusService: CampaignModificationFormStatusService,
    private fb: FormBuilder
  ) {
    super(dialog);
  }

  ngOnInit(): void {

    this.sub1 = this.pricingService.editingPricingIdAction$.subscribe(
      (data: EditingPricingData) => {
        if (data.type === this.pricingType)
          this.currentIndex = data.index;
      }
    );

    this.sub2 = this.pricingService.formStatusAction$.subscribe(
      (data: FormStatusByType) => {
        if (data.type === this.pricingType)
          this.status = data.formStatus;
      }
    );  
     
  }

  ngOnDestroy(): void {
    if (this.sub1)
      this.sub1.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.formSubscription)
      this.formSubscription.unsubscribe();
  }

  public get formArray(): FormArray {
    return this.form.get(PricingType[this.pricingType]) as FormArray;
  }
  public get formControl(): FormGroup {
    return this.form.get(PricingType[this.pricingType]+'Form') as FormGroup;
  }

  addItem(): void {
    this.pricingService.setFormStatus(FormStatus.New, this.pricingType);
    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
  }

  cancelEdit(): void {
    this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
  }

  saveItem(pricingData: PricingDetail): void {
    if (this.status === FormStatus.New) {
      this.addFAData(pricingData);
    }
    else if (this.status === FormStatus.Edit && this.currentIndex > -1) {
      this.updateFAData(this.currentIndex, pricingData);
    }
    this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
    this.campaignModificationFormStatusService.setFormStatuses(this.getTabType(this.pricingType), true);
  }

  editItem(index: number): void {
    let editingPrice = this.formArray.at(index).value as PricingDetail;
    if (editingPrice) {
      this.pricingService.setFormStatus(FormStatus.Edit, this.pricingType);
      this.pricingService.setCurrentPricing({ index: index, data: editingPrice, type: this.pricingType });
    }
  }

  deleteItem(index: number): void {
    this.removeFAData(index);
    this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
    this.campaignModificationFormStatusService.setFormStatuses(this.getTabType(this.pricingType), true);
  }

  private updateFAData(index: number, price: PricingDetail) {
    this.formArray.at(this.currentIndex).patchValue({
      annualMileageUnit: price.annualMileageUnit,
      yearKms: price.yearKms,
      termInMonths: price.termInMonths,
      monthFee: price.monthFee,
      monthFeeExcludingTaxes: price.monthFeeExcludingTaxes,
      debitInterest: price.debitInterest,
      effectiveInterest: price.effectiveInterest,
      totalAmountToBePaid: price.totalAmountToBePaid,
      excessMileageRate: price.excessMileageRate,
      underMileageRate: price.underMileageRate,
      serviceRates: price.serviceRates,
      pricingId: price.pricingId,
      downPayment: price.downPayment,
    })
  }  

  get pricings() {
    return this.formArray.value as PricingDetail[];
  }
  private removeFAData(index: number) {
    this.formArray.removeAt(index);
  }

  private addFAData(price: PricingDetail) {
    this.formArray.push(this.fb.group({
      annualMileageUnit: price.annualMileageUnit,
      yearKms: price.yearKms,
      termInMonths: price.termInMonths,
      monthFee: price.monthFee,
      monthFeeExcludingTaxes: price.monthFeeExcludingTaxes,
      debitInterest: price.debitInterest,
      effectiveInterest: price.effectiveInterest,
      totalAmountToBePaid: price.totalAmountToBePaid,
      excessMileageRate: price.excessMileageRate,
      underMileageRate: price.underMileageRate,
      serviceRates: price.serviceRates,
      pricingId: price.pricingId,
      downPayment: price.downPayment,
    }))
  }

  private getTabType(pricingType: PricingType): TabType {
    if (pricingType == PricingType.lease)
      return TabType.LeasingPrices;
    else
      return TabType.LoanPrices;
  }
}

PricingListComponent tiene una lista de PricingListItemComponent:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { Observable, Subscription } from 'rxjs';
import { EditingPricingData, FormStatusByType, PricingDetail, PricingDetailBase, SalePriceDetail } from '../../../campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { MatDialog } from '@angular/material/dialog';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { PricingService } from '../../pricing-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';

@Component({
  selector: 'pm-pricing-list',
  templateUrl: './pricing-list.component.html',
  styleUrls: ['./pricing-list.component.css']
})
export class PricingListComponent extends ComponentBase implements OnInit {
  @Input() pricings: PricingDetailBase[] = [];
  @Input() mileageUnit: string = "-";
  @Input() currency: string = "EUR";
  @Input() pricingType!: PricingType;
  @Input() disabled: boolean = false;
  @Input() canClone: boolean = false;
  @Input() mileageUnits!: MasterData[];
  @Output() onEditItem = new EventEmitter();
  @Output() onDeleteItem = new EventEmitter();

  sub: Subscription | undefined;
  pricingTypeEnum = PricingType;
  current_index: number = -1;
  status: FormStatus = FormStatus.Read;
  constructor(dialog: MatDialog, private pricingService: PricingService) {
    super(dialog);
  }

  ngOnInit(): void {
    this.sub = this.pricingService.editingPricingIdAction$.subscribe(
      (data: EditingPricingData) => {
        if (data.type === this.pricingType)
          this.current_index = data.index;
      }
    );
    this.sub = this.pricingService.formStatusAction$.subscribe(
      (data: FormStatusByType) => {
        if (data.type === this.pricingType)
          this.status = data.formStatus;
      }
    );
  }

  editItem(index: number): void {
    if (this.status == FormStatus.Edit && this.current_index !== index) {
      this.openConfirmDialog('There is another price under edition. Discard changes and edit this price?', "Edit this price").subscribe((response) => {
        if (response) {
          this.setEditing(index);
        }
      });
    }
    else {
      if (this.status == FormStatus.New) {
        this.openConfirmDialog('You are adding a price. Discard changes and edit this price?', "Edit this price").subscribe((response) => {
          if (response) {
            this.setEditing(index);
          }
        });
      }
      else {
        this.setEditing(index);
      }
    }
  }

  deleteItem(index: number): void {
    this.openConfirmDialog('Are you sure you want to delete the price?', "Delete").subscribe((response) => {
      if (response) {
        this.onDeleteItem.emit(index);
      }
    });
  }

  get castedSalePricings(): SalePriceDetail[] {
    return this.pricings as SalePriceDetail[];
  }

  get castedLeaseLoanPricings(): PricingDetail[] {
    return this.pricings as PricingDetail[];
  }

  private setEditing(index: number): void {
    this.onEditItem.emit(index);
  }

  private openConfirmDialog(message: string, textButtonAccept: string): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept }
    });

    return dialogRef.afterClosed();
  }
}

Y PricingListItemComponent:

import { Component, EventEmitter, Input, Output } from '@angular/core';
import { PricingDetail, PricingDetailBase, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';

@Component({
    selector: '[pricing-list-item]',
    templateUrl: './pricing-list-item.component.html',
    styleUrls: ['./pricing-list-item.component.css']
})

export class PricingListItemComponent {
    @Input() pricing!: PricingDetailBase;
    @Input() currency: string = "EUR";
    @Input() editing: boolean = false;
    @Input() index: number = -1;
    @Input() pricingType!: PricingType;
    @Input() mileageUnits!: MasterData[];
    @Input() disabled: boolean = false;

    @Output() onEditItem = new EventEmitter();
    @Output() onDeleteItem = new EventEmitter();

    currencyTranslated: string = this.currency === "EUR" ? "€" : this.currency;

    PricingType = PricingType;

    percentageTranslated(value: string | undefined): boolean {
        if (value && value !== '' && value?.includes('%'))
            return true;
        return false;
    }

    editPricing() {
        this.onEditItem.emit(this.index);
    }

    deletePricing() {
        this.onDeleteItem.emit(this.index);
    }

    getSalePrice(): SalePriceDetail {
        console.log(this.pricing as SalePriceDetail);

        return this.pricing as SalePriceDetail;
    }

    getPricingDetail(): PricingDetail {
        return this.pricing as PricingDetail;
    }

    getMileageUnitTextToShow(): string {
        if (this.pricingType == PricingType.lease || PricingType.loan) {
            const price = this.getPricingDetail();

            if (price.annualMileageUnit && price.annualMileageUnit.length > 0) {
                if (this.mileageUnitIsInMasterData(price.annualMileageUnit))
                    return price.annualMileageUnit;
                else
                    //Return the value anyway
                    return price.annualMileageUnit;
            }
        }
        return '-';
    }

    private mileageUnitIsInMasterData(annualMileageUnit: string): boolean {
        if (this.mileageUnits) {
            return this.mileageUnits.some(unit => {
                return unit.code == annualMileageUnit;
            });
        }

        return false;
    }
}

