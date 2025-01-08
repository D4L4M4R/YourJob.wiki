Este es el html:

<div class="d-flex align-items-center justify-content-between m-2">
    <a class="text-left btn btn-link"
       [routerLink]="['../pricingsperchannel']">
        Set up pricing customization per channel
    </a>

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
</div>

<div class="row"
     *ngIf="includeLeasePrices">
    <mat-accordion>
        <mat-expansion-panel (opened)="panelLeasePrices = true"
                             [expanded]="panelLeasePrices"
                             (closed)="panelLeasePrices = false">
            <mat-expansion-panel-header>
                <mat-panel-title>
                    <h3>Lease Prices</h3>
                </mat-panel-title>
            </mat-expansion-panel-header>
            <div class="content-pricing-modification">
                <div class="row">
                    <div class="col-12">
                        <div class="row">
                            <div class="col-md-12">
                                <pm-pricing-orchestrator [pricingType]="PricingType.lease"
                                                         [form]="mainForm"
                                                         [disabled]="mainForm.disabled"
                                                         [mileageUnits]="mileageUnits"
                                                         [currency]="campaignDetail.currency"
                                                         [vat]="campaignDetail.vat"></pm-pricing-orchestrator>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </mat-expansion-panel>
    </mat-accordion>
</div>

<div class="row"
     *ngIf="includeLoanPrices">
    <mat-accordion>
        <mat-expansion-panel (opened)="panelLoanPrices = true"
                             [expanded]="panelLoanPrices"
                             (closed)="panelLoanPrices = false">
            <mat-expansion-panel-header>
                <mat-panel-title>
                    <h3>Loan Prices</h3>
                </mat-panel-title>
            </mat-expansion-panel-header>
            <div class="content-pricing-modification">
                <div class="row">
                    <div class="col-12">
                        <div class="row">
                            <div class="col-md-12">
                                <pm-pricing-orchestrator [pricingType]="PricingType.loan"
                                                         [form]="mainForm"
                                                         [mileageUnits]="mileageUnits"
                                                         [currency]="campaignDetail.currency"
                                                         [vat]="campaignDetail.vat"></pm-pricing-orchestrator>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </mat-expansion-panel>
    </mat-accordion>
</div>

<div class="row"
     *ngIf="includeSalePrice">
    <mat-accordion>
        <mat-expansion-panel (opened)="panelSalePrice = true"
                             [expanded]="panelSalePrice"
                             (closed)="panelSalePrice = false">
            <mat-expansion-panel-header>
                <mat-panel-title>
                    <h3>Sale Price</h3>
                </mat-panel-title>
            </mat-expansion-panel-header>
            <div class="content-pricing-modification">
                <div class="col-md-12">
                    <pm-sale-price [parentForm]="this.saleForm"></pm-sale-price>
                </div>
            </div>
        </mat-expansion-panel>
    </mat-accordion>
</div>


Este es el código del componente:

import { Component, ElementRef, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { CampaignDetail, CarDetail, I18NitemDetail, PricingDetail, SalePriceDetail } from '../campaign-detail';
import { PricingService } from './pricing-modification.service';
import { Observable, Subscription } from 'rxjs';
import { ActivatedRoute } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { CampaignModificationService } from '../campaign-modification.service';
import { MasterData } from 'src/app/masterData/masterData';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { PricingType } from 'src/app/enums/pricingType';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { CampaignModificationGlobalSectionBase } from '../campaign-modification-sections/campaign-modification-global-section-base';
import { CampaignModificationMapperService } from '../campaign-modification-mapper.service';
import { DatePipe } from '@angular/common';
import { SalePrice } from 'src/app/shared/pricingList/Pricing';
import { AuthService } from 'src/app/core/auth.service';
import { PolicyTypes } from 'src/app/core/common';

@Component({
  selector: 'pm-pricing',
  templateUrl: './pricing-modification.component.html',
  styleUrls: ['./pricing-modification.component.css']
})
export class PricingModificationComponent extends CampaignModificationGlobalSectionBase implements OnInit, OnDestroy {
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

  includeSalePrice: boolean = false;
  includeLeasePrices: boolean = true;
  includeLoanPrices: boolean = true;

  mainForm!: FormGroup;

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
    super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, datePipe, TabType.Images, 1,authService);
    
  }

  override ngOnInit(): void {
    super.ngOnInit();
    if(!this.hasModificationPermission())
      this.mainForm.disable();
  }

  protected override onSubmit(): boolean {
    let saleValid = (this.includeSalePrice && this.saleForm.valid) || !this.includeSalePrice;
    let leaseValid = (this.includeLeasePrices && this.leaseForm.value as PricingDetail[] && (this.leaseForm.value as PricingDetail[]).length>0) || !this.includeLeasePrices;
    let loanValid = (this.includeLoanPrices && this.loanForm.value as PricingDetail[] && (this.loanForm.value as PricingDetail[]).length>0) || !this.includeLoanPrices;
    if (saleValid && leaseValid && loanValid) {
      if(!this.checkAtLeastOne()){
        this.openDialog('Review the data and include at least one price of a type');
        return false;
      } else{
        if (this.campaignDetailResolved?.campaignModificationEntity)
        {
          let pricings = this.leaseForm.value as PricingDetail[];
          let pricingsLoan = this.loanForm.value as PricingDetail[];
          this.campaignDetailResolved.campaignModificationEntity.leasingPrices = [...pricings];
          this.campaignDetailResolved.campaignModificationEntity.loanPrices = [...pricingsLoan];
          let saleFormValue = {...this.saleForm.value} as SalePriceDetail;
          let saleAux = this.includeSalePrice ? [saleFormValue] : [];
          this.campaignDetailResolved.campaignModificationEntity.salePrices = saleAux;
        }
        this.markPristine();
        return true;
      }
    }
    else{
      this.openDialog('In you switch to include a type of price, please make sure you include the data correctly');
    }

    this.mainForm.markAllAsTouched();

    return false;
  }
  checkAtLeastOne():boolean{
    let withSale = (this.includeSalePrice && this.saleForm.valid);
    let withLease = (this.includeLeasePrices && this.leaseForm.value as PricingDetail[] && (this.leaseForm.value as PricingDetail[]).length>0);
    let withLoan = (this.includeLoanPrices && this.loanForm.value as PricingDetail[] && (this.loanForm.value as PricingDetail[]).length>0);
    return withSale || withLease || withLoan;
  }

  protected loadInitialInformation(): void {
    this.mainForm = this.fb.group({
      lease: this.fb.array([]),
      loan: this.fb.array([]),
      sale: this.fb.group({
        pricingId: [null, [Validators.required]],
        price: [null, [Validators.required]],
        priceExcludingTaxes: [null],
        vat: [null]
      }),
    });

console.log(this.campaignDetailResolved);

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

      this.includeLeasePrices = (this.campaignDetail.pricings && this.campaignDetail.pricings.length > 0) ?? false;
      this.includeLoanPrices = (this.campaignDetail.loanPrices && this.campaignDetail.loanPrices.length > 0) ?? false;

      this.initSaleData();
      this.initLoanData();
      this.initLeaseData();
    }
  }
  private initSaleData() {
    if (this.campaignDetail.salePrices && this.campaignDetail.salePrices.length > 0) {
      let salePrice = this.campaignDetail.salePrices[0];
      this.saleForm.patchValue({
        pricingId: salePrice.pricingId,
        price: salePrice.price,
        priceExcludingTaxes: salePrice.priceExcludingTaxes,
        vat: this.campaignDetail.vat
      });
      this.includeSalePrice = this.campaignDetail.salePrices && this.campaignDetail.salePrices.length > 0;
    }
  }  
  private initLeaseData() {
    let pricings = this.campaignDetail.pricings ? [...this.campaignDetail.pricings] : [];

    if (pricings && pricings.length > 0) {
      pricings.forEach(price => {
        this.addFAData(price,this.leaseForm);
      })
    }
    else {
      this.leaseForm.reset();
    }   
  }
  private initLoanData() {
    let pricingsLoan = this.campaignDetail.loanPrices ? [...this.campaignDetail.loanPrices] : [];

    if (pricingsLoan && pricingsLoan.length > 0) {
      pricingsLoan.forEach(price => {
        this.addFAData(price,this.loanForm);
      })
    }
    else {
      this.loanForm.reset();
    }
  }
  private addFAData(price: PricingDetail, formArray:FormArray) {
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
  get loanForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.loan]) as FormArray;
  }
  get leaseForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.lease]) as FormArray;
  }
  get saleForm() : FormGroup{
    return this.mainForm.get('sale') as FormGroup;
  }
  canDeactivate(): Observable<boolean> {
    let validLease = this.includeLeasePrices ? this.leaseForm.value as PricingDetail[] && (this.leaseForm.value as PricingDetail[]).length>0 : true;
    let validLoan = this.includeLoanPrices ? this.loanForm.value as PricingDetail[] && (this.loanForm.value as PricingDetail[]).length>0 : true;
    let validSale = this.includeSalePrice ? this.saleForm.valid : true;
    return this.canDeactivateBase(validLease && validLoan && validSale);
  }

  protected markPristine() {
    this.mainForm.markAsPristine();    
  }

  onToggleChangeIncludeSalePrice(event: any) {
    const saleGroup = this.mainForm.get('sale') as FormGroup;

    if (!event.checked) {
      this.sub2 = this.openGenericConfirmDialog('If you unckeck this option, sale price will be removed from the campaign. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
        if (response) {
          this.includeSalePrice = false;

          saleGroup.reset();
          saleGroup.disable();

          this.campaignModificationFormStatusService.setFormStatuses(TabType.SalePrices, true);

          return;
        }
        else {
          event.source.checked = true;

          saleGroup.enable();
        }
      });
    }
    else {
      this.includeSalePrice = true;
      setTimeout(() => {
        if (this.salePriceDiv) {
          this.salePriceDiv.nativeElement.scrollIntoView({ behavior: "smooth", block: "start" });
        }
      }, 0);
    }
  }

  onToggleChangeIncludeLeasePrices(event: any) {
    if (!event.checked) {
      this.sub2 = this.openGenericConfirmDialog('If you unckeck this option, all prices will be removed and no lease prices will be sent to the campaign. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
        if (response) {
          this.includeLeasePrices = false;
          this.leaseForm.reset();
          this.campaignModificationFormStatusService.setFormStatuses(TabType.LeasingPrices, true);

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
          this.campaignModificationFormStatusService.setFormStatuses(TabType.LoanPrices, true);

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


Este es el código de CampaignModificationGlobalSectionBase:

import { Directive, QueryList, ViewChildren } from "@angular/core";
import { FormGroup } from "@angular/forms";
import { UnitOfMeasureComponent } from "../controls/unit-of-measure/unit-of-measure.component";
import { ListControlComponent } from "../controls/list-control/list-control.component";
import { ListCommaSeparatedControlComponent } from "../controls/list-comma-separated-control/list-comma-separated-control.component";
import { TextWithMasterComponentComponent } from "../controls/text-with-master-component/text-with-master-component.component";
import { ComponentBase } from "src/app/core/componentBase";
import { MatDialog, MatDialogRef } from "@angular/material/dialog";
import { Observable, Subscription, map, of } from "rxjs";
import { ConfirmDialogSimplyComponent } from "src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component";
import { CampaignModificationFormStatusService, TabType } from "../campaign-modification-form-status.service";
import { CampaignDetailResolved } from "../CampaignDetailResolved";
import { ActivatedRoute } from "@angular/router";
import { DatePipe } from "@angular/common";
import { MaintenanceInfoItemComponent } from "./maintenance-information/controls/maintenance-info-item/maintenance-info-item.component";
import { CustomAttributesItemComponent } from "./custom-attributes/custom-attributes-item/custom-attributes-item.component";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import { CampaignModificationService } from "../campaign-modification.service";
import { CampaignModificationMapperService } from "../campaign-modification-mapper.service";
import ConfirmDialogSummaryComponent from "src/app/shared/confirm-dialog-summary/confirm-dialog-summary.component";
import { BulletpointsComponent } from "../controls/bulletpoints/bulletpoints.component";
import { CustomAttributesKeys } from "./custom-attributes/CustomAttributesKeys";
import { EnumStatusApiCall } from "src/app/enums/enumStatusApiCall";
import { ResumeApiCallsDialogEntity } from "src/app/shared/resume-api-calls-dialog/resume-api-calls-dialog-entity";
import { ResumeApiCallsDialogComponent } from "src/app/shared/resume-api-calls-dialog/resume-api-calls-dialog.component";
import { apiCallDetail } from "src/app/shared/resume-api-calls-dialog/apiCallDetail";
import { AuthService } from "src/app/core/auth.service";
import { PolicyTypes } from "src/app/core/common";

@Directive()
export abstract class CampaignModificationGlobalSectionBase extends ComponentBase {
  @ViewChildren(UnitOfMeasureComponent) unitOfMeasureControls: QueryList<UnitOfMeasureComponent> | undefined;
  @ViewChildren(ListControlComponent) listControls: QueryList<ListControlComponent> | undefined;
  @ViewChildren(ListCommaSeparatedControlComponent) listCommaControls: QueryList<ListCommaSeparatedControlComponent> | undefined;
  @ViewChildren(TextWithMasterComponentComponent) listTextWithMaster: QueryList<TextWithMasterComponentComponent> | undefined;
  @ViewChildren(MaintenanceInfoItemComponent) maintenance: QueryList<MaintenanceInfoItemComponent> | undefined;
  @ViewChildren(CustomAttributesItemComponent) ca: QueryList<CustomAttributesItemComponent> | undefined;
  @ViewChildren(BulletpointsComponent) bp: QueryList<BulletpointsComponent> | undefined;
  _formStatuses: Map<TabType, boolean> | undefined;
  campaignDetailResolved: CampaignDetailResolved | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  subFormStatuses: Subscription | undefined;
  subModify: Subscription | undefined;
  level: number;
  customAttributesKeys$!: Observable<string[] | undefined>;
  constructor(dialog: MatDialog,
    protected campaignModificationFormStatusService: CampaignModificationFormStatusService,
    private campaignModificationService: CampaignModificationService,
    private campaignModificationMapperService: CampaignModificationMapperService,
    private route: ActivatedRoute,
    private datePipe: DatePipe,
    protected tabType: TabType,
    level: number,
    private authService: AuthService) {
    super(dialog);
    this.level = level;
  }
  protected abstract initForm(): void;
  protected abstract onSubmit(): boolean;
  protected abstract markPristine(markDirty: boolean): void;
  protected abstract loadInitialInformation(): void;
  protected abstract canDeactivate(): Observable<boolean>;


  ngOnInit(): void {
    //Get the current status of the forms
    this.subFormStatuses = this.campaignModificationFormStatusService.formStatuses$.subscribe(s => {
      this._formStatuses = s;
    })
    this.sub3 = this.campaignModificationFormStatusService.sendAPI$.subscribe(() => {
      let result = this.onSubmit();
      if (result)
        this.callAPI();      
    });
    if (this.level === 1) {
      this.sub = this.route.parent!.data.subscribe(data => {
        this.campaignDetailResolved = data['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved.error) {
          this.openDialog(this.campaignDetailResolved.error);
        }
        else {
          this.loadInitialInformation();
          this.markPristine(false);
        }
      });
    }
    else {
      this.sub = this.route.parent!.parent!.data.subscribe(data => {
        this.campaignDetailResolved = data['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved.error) {
          this.openDialog(this.campaignDetailResolved.error);
        }
        else {
          this.loadInitialInformation();
          this.markPristine(false);
        }
      });
    }
    this.customAttributesKeys$ = this.getAttributesKeys()
      .pipe(map(data => (<CustomAttributesKeys>data).customAttributesKeys?.split(',')))
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
    if (this.subModify)
      this.subModify.unsubscribe();
    if (this.subFormStatuses)
      this.subFormStatuses.unsubscribe();
  }

  protected openConfirmDialog(isValid: boolean): Observable<boolean> {
    if (!isValid) {
      return this.openGenericConfirmDialog('Form is not valid, lost the changes and change the tab?', null, false)
    } else {
      //Persist changes if form is valid
      this.onSubmit();
    }
    return of(true);
  }

  protected openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

  protected formatDateString(dateString: string | undefined): string | null {
    if (dateString) {
      const date = new Date(dateString);
      return this.datePipe.transform(date, 'yyyy-MM-dd');
    }
    return null;
  }
  protected formatDateStringToUniversal(dateString: string | undefined): string | undefined {
    if (dateString && dateString !== '') {
      const date = new Date(dateString);
      return this.datePipe.transform(date, 'yyyy-MM-dd') + 'T00:00:00.0000000Z';
    }
    return undefined;
  }
  protected getFormGroup(control: any): FormGroup {
    return control as FormGroup;
  }

  protected getAttributesKeys(): Observable<EntityTrackerError | CustomAttributesKeys> {
    return this.campaignModificationService.getCustomAttributesKeys(this.campaignDetailResolved?.campaignDetail?.countrySource)
  }
  protected canDeactivateBase(isValid: boolean): Observable<boolean> {
    return this.openConfirmDialog(isValid);
  }
  private callAPI() {
    let modifications: TabType[] = [];
    if (this._formStatuses) {
      this._formStatuses?.forEach((value, key) => {
        if (value) {
          modifications.push(key);
        }
      });
    }
    if (modifications.length === 0) {
      this.openDialog(`No changes are detected`);
    } else {
      if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity && this.campaignDetailResolved.campaignDetail) {
        const currentDateToSave = this.campaignDetailResolved.campaignModificationEntity;
        const campaign = this.campaignDetailResolved.campaignDetail;
        let campaignEdit = this.campaignModificationMapperService.mapDataToCampaignEdit(currentDateToSave, campaign);
        if (campaignEdit && currentDateToSave?.images) {
          this.subModify = this.campaignModificationService.updateCampaignAllInfo(campaignEdit, currentDateToSave.leasingPrices, currentDateToSave.loanPrices, currentDateToSave.salePrices, currentDateToSave.images, modifications).subscribe(
            {
              next: (data: { campaign: any, images: any, lease: any, sale: any, loan: any } | EntityTrackerError) => {
                if ('campaign' in data && 'images' in data && 'lease' in data && 'sale' in data && 'loan' in data) {
                  if (data.campaign.status == EnumStatusApiCall.OK &&
                    data.images.status == EnumStatusApiCall.OK &&
                    data.lease.status == EnumStatusApiCall.OK &&
                    data.sale.status == EnumStatusApiCall.OK &&
                    data.loan.status == EnumStatusApiCall.OK) {

                    this.onSaveComplete();
                  }
                }
                this.resetCalls(data);

                this.openResumeCallApiDialog(data);
              },
              error: (error: EntityTrackerError) => this.onSaveErrorSummary(error)
            }
          );
        }
        else {
          this.openDialog('No data to store. Ask support for assistance');
        }
      }
    }
  }
  //If error code is 409 -> read message and show a different modal
  onSaveErrorSummary(error: EntityTrackerError): void {
    const errorDict: { [key: string]: string[] } = {};
    if (error.errorNumber === 409) {
      let originalError = error.friendlyMessage;
      console.log(originalError);
      if (originalError) {
        let jsonObject = JSON.parse(originalError);
        if (jsonObject && typeof jsonObject === 'object') {
          for (const [field, errors] of Object.entries(jsonObject)) {
            if (Array.isArray(errors)) {
              errorDict[field] = errors;
            }
            else if (typeof errors === 'string') {
              errorDict[field] = [errors];
            }
          }
          this.openDialogSummary(errorDict);
        }
        else {
          console.log(originalError);
          this.onSaveError(error);
        }
      }
      else {
        console.log(originalError);
        this.onSaveError(error);
      }
    }
    else {
      //Generic management
      this.onSaveError(error);
    }
  }
  protected openDialogSummary(errors: { [key: string]: string[] }): MatDialogRef<ConfirmDialogSummaryComponent, any> {
    var dialogRef = this.dialog.open(ConfirmDialogSummaryComponent, {
      data: { title: "Errors returned by API", errors: errors }
    });
    return dialogRef;
  }
  onSaveComplete() {
    this.openDialog(`Information stored correctly`);
  }

  private openResumeCallApiDialog(dataFromApi: any): void {
    const resumeEntity = new ResumeApiCallsDialogEntity();

    resumeEntity.title = 'Responses returned from API';
    resumeEntity.details = Object.keys(dataFromApi).map((key) => ({
      service: key,
      status: dataFromApi[key].status as EnumStatusApiCall,
      message: dataFromApi[key].message,
    }));

    this.dialog.open(ResumeApiCallsDialogComponent, {
      data: resumeEntity
    });
  }

  private resetCalls(dataFromApi: any): void {
    let thereIssomeKo = false;

    Object.entries(dataFromApi).forEach(([key, value]) => {
      const apiDetail = value as apiCallDetail;

      if (apiDetail.status !== EnumStatusApiCall.KO) {
        switch (key) {
          case 'campaign':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.Metadata, false);
            break;
          case 'lease':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.LeasingPrices, false);
            break;
          case 'sale':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.SalePrices, false);
            break;
          case 'loan':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.LoanPrices, false);
            break;
          case 'images':
            this.campaignModificationFormStatusService.setFormStatuses(TabType.Images, false);
            break;
        }
      }
      else
      thereIssomeKo = true;
    });

    if (!thereIssomeKo)
      this.campaignModificationFormStatusService.resetFormStatuses();
  }
  protected hasModificationPermission():boolean{
    return this.authService.hasModificationPermission();
  }
  
}

Y este es el código de ComponentBase:

import { MatDialog, MatDialogRef } from "@angular/material/dialog";
import { EntityTrackerError } from "./entityTrackerError";
import { SimpleDialogComponent } from "../shared/simple-dialog/simple-dialog.component";
import { Directive } from "@angular/core";

@Directive()
export class ComponentBase
{
    constructor(public dialog: MatDialog)
    {
        
    }

    protected onSaveError(error: EntityTrackerError): void {
        this.openDialog(error?.friendlyMessage??(error?.message??'Some error'));
    }
      
    protected openDialog(message: string): MatDialogRef<SimpleDialogComponent,any> {
        var dialogRef = this.dialog.open(SimpleDialogComponent, {
            data: message
        });
        return dialogRef;
    }
}