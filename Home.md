Ahora tengo que testear este componente:

import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ComponentBase } from 'src/app/core/componentBase';
import { PricingService } from '../pricing-modification.service';
import { PricingType } from 'src/app/enums/pricingType';
import { EditingPricingData, FormStatusByType, PricingDetail, PricingDetailBase, SalePriceDetail } from '../../campaign-detail';
import { MasterData } from 'src/app/masterData/masterData';
import { FormArray, FormBuilder, FormControl, FormGroup } from '@angular/forms';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { Subscription } from 'rxjs';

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
    return this.form.get(PricingType[this.pricingType] + 'Form') as FormGroup;
  }

  addItem(): void {
    this.pricingService.setFormStatus(FormStatus.New, this.pricingType);
    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
  }

  cancelEdit(): void {
    this.pricingService.setFormStatus(FormStatus.Read, this.pricingType);
    this.pricingService.setCurrentPricing({ index: -1, data: undefined, type: this.pricingType });
  }

  saveItem(pricingData: PricingDetailBase): void {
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

  private updateFAData(index: number, priceRaw: PricingDetailBase) {
    if (this.pricingType == PricingType.sale) {
      const price = priceRaw as SalePriceDetail;

      this.formArray.at(this.currentIndex).patchValue({
        pricingId: price.pricingId,
        price: price.price,
        priceExcludingTaxes: price.priceExcludingTaxes,
        type: price.type,
      })
    }
    else {
      const price = priceRaw as PricingDetail;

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
  }

  get pricings() {
    if (this.pricingType == PricingType.sale)
      return this.formArray.value as SalePriceDetail[];
    else
      return this.formArray.value as PricingDetail[];
  }

  private removeFAData(index: number) {
    this.formArray.removeAt(index);
  }

  private addFAData(priceRaw: PricingDetailBase) {
    if (this.pricingType == PricingType.sale) {
      const price = priceRaw as SalePriceDetail;

      this.formArray.push(this.fb.group({
        pricingId: price.pricingId,
        price: price.price,
        priceExcludingTaxes: price.priceExcludingTaxes,
        type: price.type,
      }))
    }
    else {
      const price = priceRaw as PricingDetail;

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
  }

  private getTabType(pricingType: PricingType): TabType {
    if (pricingType == PricingType.lease)
      return TabType.LeasingPrices;
    else
      return TabType.LoanPrices;
  }
}


Y esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { PricingOrchestratorComponent } from './pricing-orchestrator.component';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormGroup, FormControl, FormArray } from '@angular/forms';
import { of } from 'rxjs';
import { PricingService } from '../pricing-modification.service';
import { PricingType } from 'src/app/enums/pricingType';

fdescribe('PricingOrchestratorComponent', () => {
  let component: PricingOrchestratorComponent;
  let fixture: ComponentFixture<PricingOrchestratorComponent>;
  /*let mockService = {
    editingPricingIdAction$: Observable<EditingPricingData|undefined>,
    formStatusAction$: Observable<FormStatusByType|undefined>
  }*/
  let mockService;
  mockService = jasmine.createSpyObj(['setFormStatus', 'setCurrentPricing']);
  mockService.editingPricingIdAction$ = of();
  mockService.formStatusAction$ = of();

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [PricingOrchestratorComponent],
      providers: [
        { provide: PricingService, useValue: mockService },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
      ]
    });
    fixture = TestBed.createComponent(PricingOrchestratorComponent);
    component = fixture.componentInstance;
    component.pricingType = PricingType.lease;
    component.form = new FormGroup(
      {
        lease: new FormArray([new FormGroup({})]),
        loan: new FormArray([new FormGroup({})]),
        sale: new FormArray([new FormGroup({})])
      }
    );
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  describe('backend', () => {

  });
});


He puesto el decribe con el texto 'backend' para los métodos, pero luego tendré que testear el html así que crearé otro describe 'frontend' para esa parte