Tengo en Angular este servicio:

import { Injectable } from '@angular/core';
import { Observable, Subject } from 'rxjs';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';

@Injectable({
  providedIn: 'root'
})
export class MarketPricingsService {

  private marketplacesPrices: CampaignMarketplaceDetail[] = [];
  private marketplacesPricesSubject = new Subject<CampaignMarketplaceDetail[]>();
  public marketplacesPrices$: Observable<CampaignMarketplaceDetail[]> = this.marketplacesPricesSubject.asObservable();

  setMarketplacePrices(campaignMarketplaceDetail: CampaignMarketplaceDetail): void {
    if (!campaignMarketplaceDetail.marketplaceId)
      throw new Error("No marketplaceId specified to set Marketplace prices.");

    const index = this.marketplacesPrices.findIndex(detail => 
      detail.marketplaceId == campaignMarketplaceDetail.marketplaceId
    );

    if (index == -1)
      this.marketplacesPrices.push(campaignMarketplaceDetail);

    this.marketplacesPricesSubject.next(this.marketplacesPrices);
  }

  setLeasePrices(marketplaceId: string, prices: PricingDetail[]): void {
    const index = this.marketplacesPrices.findIndex(detail => 
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPrices[index].pricings = prices;

    this.marketplacesPricesSubject.next(this.marketplacesPrices);
  }

  setLoanPrices(marketplaceId: string, prices: PricingDetail[]): void {
    const index = this.marketplacesPrices.findIndex(detail => 
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPrices[index].loanPrices = prices;

    this.marketplacesPricesSubject.next(this.marketplacesPrices);
  }

  setSalePrice(marketplaceId: string, price: SalePriceDetail): void {
    const index = this.marketplacesPrices.findIndex(detail => 
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPrices[index].salePrices = [price];

    this.marketplacesPricesSubject.next(this.marketplacesPrices);
  }

  getMarkeplacePricesDetail(marketplaceId: string): CampaignMarketplaceDetail | undefined {
    const marketplaceDetail = this.marketplacesPrices.find(detail => 
      detail.marketplaceId == marketplaceId
    );

    return marketplaceDetail;
  }

  getAllMarkeplacePrices(): CampaignMarketplaceDetail[] {
    return this.marketplacesPrices;
  }
}


Las entidades:

import { CampaignMarketplaceDetail } from "../../campaign-detail";

export class CampaignMarketplaceDetailConfig extends CampaignMarketplaceDetail {
    leaseAvailableChecked: boolean = false
    loanAvailableChecked: boolean = false
    saleAvailableChecked: boolean = false
    leaseGlobalInfoChecked: boolean = false
    loanGlobalInfoChecked: boolean = false
    saleGlobalInfoChecked: boolean = false
}

export class CampaignMarketplaceDetail {
  marketplaceId: string | undefined
  status: string | undefined
  publicationDate: any | undefined
  cancelDate: any | undefined
  errorDetail: string | undefined
  externalId: any | undefined
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: any[] | undefined
  availableFinanceModes: string[] | undefined
}

Este componente que es el principal del desarrollo que estoy llevando a cabo:

import { Component, Input, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable, Subscription } from 'rxjs';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { MarketPricingsService } from '../market-pricings.service';

@Component({
  selector: 'pm-marketplace-pricings',
  templateUrl: './marketplace-pricings.component.html',
  styleUrls: ['./marketplace-pricings.component.css']
})
export class MarketplacePricingsComponent extends ComponentBase implements OnInit, OnDestroy, OnChanges {
  @Input() marketplaceId: string | undefined;
  @Input() campaignPricings: PricingDetail[] | undefined;
  @Input() campaignSalePrices: SalePriceDetail[] | undefined;
  @Input() campaignLoanPrices: PricingDetail[] | undefined;
  @Input() mileageUnits: MasterData[] = [];
  @Input() currency!: string;
  @Input() vat!: number;

  campaignMarketplaceDetail: CampaignMarketplaceDetail | undefined;
  PricingType = PricingType;
  mainForm!: FormGroup;

  showLease: boolean = false;
  showLoan: boolean = false;
  showSale: boolean = false;
  thereIsLeaseGlobalInfo: boolean = false;
  thereIsLoanGlobalInfo: boolean = false;
  thereIsSaleGlobalInfo: boolean = false;

  panelLeasePrices: boolean = true;
  panelLoanPrices: boolean = true;
  panelSalePrice: boolean = true;

  leaseAvailableChecked: boolean = true;
  loanAvailableChecked: boolean = true;
  saleAvailableChecked: boolean = true;

  leaseGlobalInfoChecked: boolean = true;
  loanGlobalInfoChecked: boolean = true;
  saleGlobalInfoChecked: boolean = true;

  subConfirmDialog: Subscription | undefined;
  subLease: Subscription | undefined;
  subLoan: Subscription | undefined;
  subSale: Subscription | undefined;

  constructor(
    private fb: FormBuilder,
    // authService: AuthService,
    // campaignModificationService: CampaignModificationService,
    // campaignModificationFormStatusService: CampaignModificationFormStatusService,
    // campaignModificationMapperService: CampaignModificationMapperService,
    // datePipe: DatePipe,
    //private route: ActivatedRoute,
    private marketPricingsService: MarketPricingsService,
    dialog: MatDialog
  ) {
    //super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, datePipe, TabType.Images, 1,authService);
    super(dialog);
  }

  ngOnInit(): void {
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

    this.subLease = this.mainForm.get("lease")?.valueChanges.subscribe((pricings: PricingDetail[]) => {
      if (this.marketplaceId)
        this.marketPricingsService.setLeasePrices(this.marketplaceId, pricings);
    });

    this.subLoan = this.mainForm.get("loan")?.valueChanges.subscribe((pricings: PricingDetail[]) => {
      if (this.marketplaceId)
        this.marketPricingsService.setLoanPrices(this.marketplaceId, pricings);
    });

    this.subSale = this.mainForm.get("sale")?.valueChanges.subscribe((pricing: SalePriceDetail) => {
      if (this.marketplaceId)
        this.marketPricingsService.setSalePrice(this.marketplaceId, pricing);
    });
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['marketplaceId'] && changes['marketplaceId'].currentValue) {
      this.initializeMarketplaceDetail();
    }
  }

  ngOnDestroy(): void {
    if (this.subConfirmDialog)
      this.subConfirmDialog.unsubscribe();

    if (this.subLease)
      this.subLease.unsubscribe();

    if (this.subLoan)
      this.subLoan.unsubscribe();

    if (this.subSale)
      this.subSale.unsubscribe();
  }

  get loanForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.loan]) as FormArray;
  }
  get leaseForm(): FormArray {
    return this.mainForm.get(PricingType[PricingType.lease]) as FormArray;
  }
  get saleForm(): FormGroup {
    return this.mainForm.get('sale') as FormGroup;
  }

  onLeaseAvailableChange(event: any) {
    this.leaseAvailableChecked = event.checked;
    let pricingsDetail: CampaignMarketplaceDetail | undefined;

    if (this.marketplaceId)
      pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetail(this.marketplaceId);

    if (pricingsDetail && pricingsDetail.pricings && pricingsDetail.pricings.length > 0)
      this.initLeaseData(pricingsDetail.pricings);
    else
      this.initLeaseData(this.campaignPricings);

    if (!event.checked) {
      this.leaseForm.clear();
      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.pricings = undefined;
    }
    this.leaseGlobalInfoChecked = true;
  }

  onSaleAvailableChange(event: any) {
    this.saleAvailableChecked = event.checked;
    this.initSaleData(this.campaignSalePrices && this.campaignSalePrices.length > 0 ? this.campaignSalePrices[0] : undefined);

    if (!event.checked) {
      this.saleForm.reset();
      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.salePrices = undefined;
    }
    this.saleGlobalInfoChecked = true;
  }

  onLoanAvailableChange(event: any) {
    this.loanAvailableChecked = event.checked;
    let pricingsDetail: CampaignMarketplaceDetail | undefined;

    if (this.marketplaceId)
      pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetail(this.marketplaceId);

    if (pricingsDetail && pricingsDetail.loanPrices && pricingsDetail.loanPrices.length > 0)
      this.initLeaseData(pricingsDetail.loanPrices);
    else
      this.initLeaseData(this.campaignLoanPrices);

    if (!event.checked) {
      this.loanForm.clear();
      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.loanPrices = undefined;
    }
    this.loanGlobalInfoChecked = true;
  }

  onShowLeaseGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetail?.pricings && this.campaignMarketplaceDetail?.pricings.length > 0) {
        this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, lease prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
          if (response) {
            this.initLeaseData(this.campaignPricings);
          }
          else {
            event.source.checked = false;
            this.leaseGlobalInfoChecked = false;
            return;
          }
        });
      }
    }

    this.leaseGlobalInfoChecked = event.checked;
  }

  onShowSaleGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetail?.salePrices) {
        this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, sale prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
          if (response) {
            this.saleForm.reset();
            this.initSaleData(this.campaignSalePrices ? this.campaignSalePrices[0] : undefined);
          }
          else {
            event.source.checked = false;
            this.saleGlobalInfoChecked = false;
            return;
          }
        });
      }
    }

    this.saleGlobalInfoChecked = event.checked;
  }

  onShowLoanGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetail?.loanPrices && this.campaignMarketplaceDetail?.loanPrices.length > 0) {
        this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, loan prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
          if (response) {
            this.initLoanData(this.campaignLoanPrices);
          }
          else {
            event.source.checked = false;
            this.loanGlobalInfoChecked = false;
            return;
          }
        });
      }
    }

    this.loanGlobalInfoChecked = event.checked;
  }

  onSubmit(): void {
    console.log(this.campaignMarketplaceDetail);
    console.log(this.marketPricingsService.getAllMarkeplacePrices());

    if (this.checkValidData()) {
      if (this.saleAvailableChecked && this.campaignMarketplaceDetail) {
        this.campaignMarketplaceDetail.salePrices = [this.saleForm.value as SalePriceDetail];
      }

      console.log('Changes SENT');
    }
    else
      return;
  }

  private checkValidData(): boolean {
    if (!this.leaseAvailableChecked && !this.loanAvailableChecked && !this.saleAvailableChecked) {
      this.openDialog('Please select at least one option of price available.');
      return false;
    }

    if (this.campaignMarketplaceDetail) {
      if (this.leaseAvailableChecked) {
        if (!(this.campaignMarketplaceDetail.pricings && this.campaignMarketplaceDetail.pricings.length > 0)) {
          this.openDialog('If you select the availabe Lease option, you need to fill at least one price.');
          return false;
        }
      }
    }

    if (this.campaignMarketplaceDetail) {
      if (this.loanAvailableChecked) {
        if (!(this.campaignMarketplaceDetail.loanPrices && this.campaignMarketplaceDetail.loanPrices.length > 0)) {
          this.openDialog('If you select the availabe Loan option, you need to fill at least one price.');
          return false;
        }
      }
    }

    if (this.campaignMarketplaceDetail) {
      if (this.saleAvailableChecked && !this.mainForm.valid) {
        this.openDialog('Sale data is not valid.');
        return false;
      }
    }

    return true;
  }

  private initializeMarketplaceDetail() {
    console.log("marketplaceId:" + this.marketplaceId);

    if (this.marketplaceId)
      this.campaignMarketplaceDetail = this.marketPricingsService.getMarkeplacePricesDetail(this.marketplaceId);

    console.log("campaignMarketplaceDetail: " + JSON.stringify(this.campaignMarketplaceDetail));

    if (this.campaignMarketplaceDetail) {
      this.campaignMarketplaceDetail.availableFinanceModes = ['Lease', 'Sale', 'Loan'];
      this.mileageUnits = [{
        field: undefined,
        code: undefined,
        tenant: undefined,
        value: 'Km',
        id: undefined
      }];
    }

    if (this.campaignMarketplaceDetail) {
      console.log(this.campaignMarketplaceDetail);

      this.showLease = this.isAvailableFinanceMode(this.campaignMarketplaceDetail.availableFinanceModes, 'Lease');
      this.showLoan = this.isAvailableFinanceMode(this.campaignMarketplaceDetail.availableFinanceModes, 'Loan');
      this.showSale = this.isAvailableFinanceMode(this.campaignMarketplaceDetail.availableFinanceModes, 'Sale');

      this.thereIsLeaseGlobalInfo = !!this.campaignPricings && this.campaignPricings.length > 0;
      this.thereIsLoanGlobalInfo = !!this.campaignLoanPrices && this.campaignLoanPrices.length > 0;
      this.thereIsSaleGlobalInfo = !!this.campaignSalePrices && this.campaignSalePrices.length > 0;

      this.leaseAvailableChecked = false;
      this.saleAvailableChecked = false;
      this.loanAvailableChecked = false;

      if (this.campaignMarketplaceDetail) {
        if (this.campaignMarketplaceDetail.pricings) {
          if (this.campaignMarketplaceDetail.pricings && this.campaignMarketplaceDetail.pricings.length > 0) {
            {
              this.initLeaseData(this.campaignMarketplaceDetail.pricings);
            }
          }
        }

        if (this.campaignMarketplaceDetail.salePrices && this.campaignMarketplaceDetail.salePrices.length > 0) {
          this.initSaleData(this.campaignMarketplaceDetail.salePrices[0])
        }

        if (this.campaignMarketplaceDetail.loanPrices) {
          if (this.campaignMarketplaceDetail.loanPrices && this.campaignMarketplaceDetail.loanPrices.length > 0) {
            this.initLoanData(this.campaignMarketplaceDetail.loanPrices);
          }
        }
      }
    }
  }

  private initSaleData(salePrice: SalePriceDetail | undefined) {
    if (salePrice) {
      this.saleForm.patchValue({
        pricingId: salePrice.pricingId,
        price: salePrice.price,
        priceExcludingTaxes: salePrice.priceExcludingTaxes,
        vat: this.vat
      });

      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.salePrices = [salePrice];
    }
  }

  private initLeaseData(pricings: PricingDetail[] | undefined) {
    if (pricings && pricings.length > 0) {
      this.leaseForm.clear();
      pricings.forEach(price => {
        this.addFormArrayData(price, this.leaseForm);
      })

      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.pricings = pricings;
    }
    else {
      this.leaseForm.clear();
    }
  }

  private initLoanData(pricingsLoan: PricingDetail[] | undefined) {
    if (pricingsLoan && pricingsLoan.length > 0) {
      this.loanForm.clear();
      pricingsLoan.forEach(price => {
        this.addFormArrayData(price, this.loanForm);
      })

      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.loanPrices = pricingsLoan;
    }
    else {
      this.loanForm.clear();
    }
  }

  private addFormArrayData(price: PricingDetail, formArray: FormArray) {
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

  private isAvailableFinanceMode(financeModes: string[] | undefined, name: string): boolean {
    if (!financeModes) return false;

    const lowercaseFinanceModes = financeModes.map(item => item.toLowerCase());

    return lowercaseFinanceModes.includes(name.toLowerCase());
  }

  private openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }
}

y su html:

<ng-container *ngIf="campaignMarketplaceDetail">
    <div class="containerColumns">
        <div class="column">
            <ng-container *ngIf="showLease">
                <mat-checkbox (change)="onLeaseAvailableChange($event)">Lease is available</mat-checkbox>

                <mat-checkbox checked="true"
                              *ngIf="thereIsLeaseGlobalInfo && leaseAvailableChecked"
                              (change)="onShowLeaseGlobalInfoChange($event)">Use Global Info</mat-checkbox>
                <mat-label *ngIf="!thereIsLeaseGlobalInfo">NO GLOBAL INFO</mat-label>
            </ng-container>
        </div>
        <div class="column">
            <ng-container *ngIf="showSale">
                <mat-checkbox (change)="onSaleAvailableChange($event)">Sale is available</mat-checkbox>
                <mat-checkbox checked="true"
                              *ngIf="thereIsSaleGlobalInfo && saleAvailableChecked"
                              (change)="onShowSaleGlobalInfoChange($event)">Use Global Info</mat-checkbox>
                <mat-label *ngIf="!thereIsSaleGlobalInfo">NO GLOBAL INFO</mat-label>
            </ng-container>

        </div>
        <div class="column">
            <ng-container *ngIf="showLoan">
                <mat-checkbox (change)="onLoanAvailableChange($event)">Loan is available</mat-checkbox>
                <mat-checkbox checked="true"
                              *ngIf="thereIsLoanGlobalInfo && loanAvailableChecked"
                              (change)="onShowLoanGlobalInfoChange($event)">Use Global Info</mat-checkbox>
                <mat-label *ngIf="!thereIsLoanGlobalInfo">NO GLOBAL INFO</mat-label>
            </ng-container>
        </div>
    </div>

    <div [formGroup]="mainForm">

        <div class="row"
             *ngIf="leaseAvailableChecked">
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
                                                                 [mileageUnits]="mileageUnits"
                                                                 [currency]="currency"
                                                                 [vat]="vat"
                                                                 [disabled]="thereIsLeaseGlobalInfo && leaseGlobalInfoChecked"></pm-pricing-orchestrator>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </mat-expansion-panel>
            </mat-accordion>
        </div>

        <div class="row"
             *ngIf="loanAvailableChecked">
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
                                                                 [currency]="currency"
                                                                 [vat]="vat"
                                                                 [disabled]="thereIsLoanGlobalInfo && loanGlobalInfoChecked"></pm-pricing-orchestrator>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </mat-expansion-panel>
            </mat-accordion>
        </div>

        <div class="row"
             *ngIf="saleAvailableChecked">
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
                            <pm-sale-price [parentForm]="this.saleForm"
                                           [disabled]="thereIsSaleGlobalInfo && saleGlobalInfoChecked"></pm-sale-price>
                        </div>
                    </div>
                </mat-expansion-panel>
            </mat-accordion>
        </div>
    </div>

    <div class="nav-buttons">
        <a (click)="onSubmit()"
           title="Persist"
           class="btn btn-info btn-sm float-right report-button"><i class="float-left bi bi-send"></i>&nbsp;<span
                  class="float-left d-none d-lg-block d-xl-block">&nbsp;Send Changes</span></a>
    </div>
</ng-container>


Dado que en el componente padre PricingModificationPerChannelComponent, que compone a MarketplacePricingsComponent puede tener varios MarketplacePricingsComponent en un mat-tab-nav-panel, este inicializa los marketplacesPrices así:

      this.campaignDetail.campaignMarketplaces?.forEach(mkDetail=> {
        this.marketPricingsService.setMarketplacePrices(mkDetail);
      });
	  
	  
Habría alguna manera de que el servicio manejase el tipo CampaignMarketplaceDetailConfig y que el componente MarketplacePricingsComponent utilizase este tipo para poder acceder a las propiedades booleanas y así activar o desactivar los mat-checkbox?
El componente padre PricingModificationPerChannelComponent no debería utilizar el tipo CampaignMarketplaceDetailConfig sino CampaignMarketplaceDetail, así que debería quedarse como está.