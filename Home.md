Tengo este componente:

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

Con este html:

<div class="row">
    <div class="col-12">
        <div class="row">
            <div [ngClass]="!disabled ? 'col-md-12 col-lg-6':''" *ngIf="!disabled">
                <pm-pricing-edit [vat]="vat"
                                 [mileageUnits]="mileageUnits"
                                 [currency]="currency"
                                 [pricingType]="pricingType"
                                 [disabled]="disabled"
                                 [form]="formControl"
                                 (onAddItem)="addItem()"
                                 (onCancelEdit)="cancelEdit()"
                                 (onSaveItem)="saveItem($event)"></pm-pricing-edit>
            </div>
            <div [ngClass]="!disabled ? 'col-md-12 col-lg-6 content-pricing-list':'col-12 content-pricing-list'">
                <pm-pricing-list [mileageUnits]="mileageUnits"
                                 [pricings]="pricings"
                                 [pricingType]="pricingType"
                                 [disabled]="disabled"
                                 (onEditItem)="editItem($event)"
                                 (onDeleteItem)="deleteItem($event)"></pm-pricing-list>
            </div>
        </div>
    </div>
</div>


Que funciona perfectamente.
Ahora estoy añadiendo este otro:

import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { ComponentBase } from 'src/app/core/componentBase';
import { NoteDetail } from '../../campaign-detail';

@Component({
  selector: 'pm-notes-orchestrator',
  templateUrl: './notes-orchestrator.component.html',
  styleUrls: ['./notes-orchestrator.component.css']
})
export class NotesOrchestratorComponent extends ComponentBase implements OnInit, OnDestroy {
  @Input() disabled: boolean = false;
  @Input() form!: FormGroup;

  constructor(dialog: MatDialog, private fb: FormBuilder) {
    super(dialog);
  }

  ngOnInit(): void {

  }

  ngOnDestroy(): void {

  }

  addItem(): void {
    // this.pricingService.setFormStatus(FormStatus.New, this.pricingType);
    // this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
  }

  cancelEdit(): void {
    // this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    // this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
  }

  saveItem(noteData: NoteDetail): void {
    // if (this.status === FormStatus.New) {
    //   this.addFAData(pricingData);
    // }
    // else if (this.status === FormStatus.Edit && this.currentIndex > -1) {
    //   this.updateFAData(this.currentIndex, pricingData);
    // }
    // this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    // this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
    // this.campaignModificationFormStatusService.setFormStatuses(this.getTabType(this.pricingType), true);
  }

  editItem(index: number): void {
    //   let editingPrice = this.formArray.at(index).value as PricingDetail;
    //   if (editingPrice) {
    //     this.pricingService.setFormStatus(FormStatus.Edit, this.pricingType);
    //     this.pricingService.setCurrentPricing({ index: index, data: editingPrice, type: this.pricingType });
    //   }
    // }
  }
  deleteItem(index: number): void {
    // this.removeFAData(index);
    // this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    // this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
    // this.campaignModificationFormStatusService.setFormStatuses(this.getTabType(this.pricingType), true);
  }
}

con este html:

<div class="row">
    <div class="col-12">
        <div class="row">
            <div [ngClass]="!disabled ? 'col-md-12 col-lg-6':''"
                 *ngIf="!disabled">
                <pm-note-edit [disabled]="disabled"
                              [form]="form"
                              (onAddItem)="addItem()"
                              (onCancelEdit)="cancelEdit()"
                              (onSaveItem)="saveItem($event)">
                </pm-note-edit>
            </div>
            <div [ngClass]="!disabled ? 'col-md-12 col-lg-6 content-pricing-list':'col-12 content-pricing-list'">
                <pm-note-edit [disabled]="disabled"
                              (onEditItem)="editItem($event)"
                              (onDeleteItem)="deleteItem($event)">
                </pm-note-edit>
            </div>
        </div>
    </div>
</div>

Por qué si es igual que el otro, me está dando estos errores?

Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.html:15:54 - error TS2345: Argument of type 'Event' is not assignable to parameter of type 'number'.

15                               (onEditItem)="editItem($event)"
                                                        ~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.ts:9:16
    9   templateUrl: './notes-orchestrator.component.html',
                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesOrchestratorComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.html:16:58 - error TS2345: Argument of type 'Event' is not assignable to parameter of type 'number'.

16                               (onDeleteItem)="deleteItem($event)">