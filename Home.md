Tengo este componente en Angular:

import { Component, Input, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable, of, Subscription } from 'rxjs';
import { CampaignDetail, CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { MarketPricingsService } from '../market-pricings.service';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { CanComponentDeactivate } from 'src/app/images-modification/images-modification.guard';
import { AuthService } from 'src/app/core/auth.service';
import { PopupService } from '../popup-global-info/popup-service.service';
import { MatRadioChange } from '@angular/material/radio';
import { ActivatedRoute } from '@angular/router';
import { CampaignDetailResolved } from 'src/app/campaign-modification/CampaignDetailResolved';

@Component({
  selector: 'pm-marketplace-pricings',
  templateUrl: './marketplace-pricings.component.html',
  styleUrls: ['./marketplace-pricings.component.css']
})
export class MarketplacePricingsComponent extends ComponentBase implements OnInit, OnDestroy, OnChanges, CanComponentDeactivate {
  @Input() marketplaceId: string | undefined;
  @Input() campaignPricings: PricingDetail[] | undefined;
  @Input() campaignSalePrices: SalePriceDetail[] | undefined;
  @Input() campaignLoanPrices: PricingDetail[] | undefined;
  @Input() mileageUnits: MasterData[] = [];
  @Input() currency!: string;
  @Input() vat!: number;

  //marketplaceId: string | undefined;

  campaignDetail!: CampaignDetail;
  //mileageUnits: MasterData[] = [];
  campaignDetailResolved: CampaignDetailResolved | undefined;

  campaignMarketplaceDetailConfig: CampaignMarketplaceDetailConfig | undefined;
  PricingType = PricingType;
  mainForm!: FormGroup;

  thereIsLeaseGlobalInfo: boolean = false;
  thereIsLoanGlobalInfo: boolean = false;
  thereIsSaleGlobalInfo: boolean = false;

  panelLeasePrices: boolean = true;
  panelLoanPrices: boolean = true;
  panelSalePrice: boolean = true;

  samePricesAsGlobals: boolean = true;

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
  subModal: Subscription | undefined;

  subResolvedData: Subscription | undefined;

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private popupService: PopupService,
    // campaignModificationService: CampaignModificationService,
    // campaignModificationFormStatusService: CampaignModificationFormStatusService,
    // campaignModificationMapperService: CampaignModificationMapperService,
    // datePipe: DatePipe,
    private route: ActivatedRoute,
    private marketPricingsService: MarketPricingsService,
    dialog: MatDialog
  ) {
    //super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, datePipe, TabType.Images, 1,authService);
    super(dialog);
  }

  canDeactivate(): Observable<boolean> {
    this.openDialog("Abandonando " + this.marketplaceId);
    // const validData = this.checkValidData();

    // if (this.hasModificationPermission()) {
    //   if (!validData)
    //     return this.openGenericConfirmDialog("Some data is not valid for current market please.", null);
    // }

    return of(true);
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

    this.route.paramMap.subscribe(params => {
      const marketplaceId = params.get('marketplaceId');

      console.log('marketplaceId: ' + marketplaceId);

      if (marketplaceId) {
        this.marketplaceId = marketplaceId;
      }
    });

    this.subResolvedData = this.route.parent?.parent?.data.subscribe(data => {
      this.campaignDetailResolved = data['resolvedData'] as CampaignDetailResolved;
      if (this.campaignDetailResolved) {
        if (this.campaignDetailResolved.error) {
          this.openDialog(this.campaignDetailResolved.error);
        }
        else {
          if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail) {
            this.campaignDetail = this.campaignDetailResolved.campaignDetail;

            this.campaignPricings = this.campaignDetail.pricings;
            this.campaignLoanPrices = this.campaignDetail.loanPrices;
            this.campaignSalePrices = this.campaignDetail.salePrices;

            this.initializeMarketplaceDetail();
          }
        }
      }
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

    if (this.subModal)
      this.subModal.unsubscribe();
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

    if (this.marketplaceId) {
      pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

      this.marketPricingsService.setLeaseAvailableChecked(this.marketplaceId, this.leaseAvailableChecked);

      if (pricingsDetail && pricingsDetail.pricings && pricingsDetail.pricings.length > 0)
        this.initLeaseData(pricingsDetail.pricings);
      else
        this.initLeaseData(this.campaignPricings);
    }

    if (!event.checked) {
      this.leaseForm.clear();
      if (this.campaignMarketplaceDetailConfig)
        this.campaignMarketplaceDetailConfig.pricings = undefined;
    }
    this.leaseGlobalInfoChecked = true;
    if (this.marketplaceId)
      this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.leaseGlobalInfoChecked);
  }

  onSaleAvailableChange(event: any) {
    this.saleAvailableChecked = event.checked;

    if (this.marketplaceId) {
      this.marketPricingsService.setSaleAvailableChecked(this.marketplaceId, this.saleAvailableChecked);
    }

    this.initSaleData(this.campaignSalePrices && this.campaignSalePrices.length > 0 ? this.campaignSalePrices[0] : undefined);

    if (!event.checked) {
      this.saleForm.reset();
      if (this.campaignMarketplaceDetailConfig)
        this.campaignMarketplaceDetailConfig.salePrices = undefined;
    }
    this.saleGlobalInfoChecked = true;
    if (this.marketplaceId)
      this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.saleGlobalInfoChecked);
  }

  onLoanAvailableChange(event: any) {
    this.loanAvailableChecked = event.checked;
    let pricingsDetail: CampaignMarketplaceDetail | undefined;

    if (this.marketplaceId) {
      pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

      this.marketPricingsService.setLoanAvailableChecked(this.marketplaceId, this.loanAvailableChecked);
    }

    if (pricingsDetail && pricingsDetail.loanPrices && pricingsDetail.loanPrices.length > 0)
      this.initLoanData(pricingsDetail.loanPrices);
    else
      this.initLoanData(this.campaignLoanPrices);

    if (!event.checked) {
      this.loanForm.clear();
      if (this.campaignMarketplaceDetailConfig)
        this.campaignMarketplaceDetailConfig.loanPrices = undefined;
    }
    this.loanGlobalInfoChecked = true;
    if (this.marketplaceId)
      this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.loanGlobalInfoChecked);
  }

  onShowLeaseGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetailConfig?.pricings && this.campaignMarketplaceDetailConfig?.pricings.length > 0) {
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
      else
        this.initLeaseData(this.campaignPricings);
    }
    else
      this.initLeaseData([]);

    this.leaseGlobalInfoChecked = event.checked;

    if (this.marketplaceId)
      this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.leaseGlobalInfoChecked);
  }

  onShowSaleGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetailConfig?.salePrices) {
        this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, sale price will be removed from the marketplace and it will be replaced with the global one. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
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

    if (this.marketplaceId)
      this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.saleGlobalInfoChecked);
  }

  onShowLoanGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetailConfig?.loanPrices && this.campaignMarketplaceDetailConfig?.loanPrices.length > 0) {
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
      else
        this.initLoanData(this.campaignLoanPrices);
    }
    else
      this.initLoanData([]);

    this.loanGlobalInfoChecked = event.checked;

    if (this.marketplaceId)
      this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.loanGlobalInfoChecked);
  }

  onRadioButtonChange(data: MatRadioChange) {
    const newValue = data.value == "globals";

    if (newValue) {
      this.subConfirmDialog = this.openGenericConfirmDialog('Selecting this option will reestablish global prices. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
        if (response) {
          if (this.samePricesAsGlobals) {
            this.leaseAvailableChecked = false;
            this.loanAvailableChecked = false;
            this.saleAvailableChecked = false;

            this.onLeaseAvailableChange(false);
            this.onLoanAvailableChange(false);
            this.onSaleAvailableChange(false);
          }
        }
        else
          return;
      });
    }

    this.samePricesAsGlobals = newValue;
  }

  onSubmit(): void {
    // console.log(this.campaignMarketplaceDetailConfig);
    // console.log(this.marketPricingsService.getAllMarkeplacePrices());

    // if (this.saleAvailableChecked && this.campaignMarketplaceDetailConfig) {
    //   this.campaignMarketplaceDetailConfig.salePrices = [this.saleForm.value as SalePriceDetail];
    // }

    if (!this.marketplaceId) return;

    if (this.checkValidData()) {
      const allMarketplacesPricings = this.marketPricingsService.getMarkeplacePrices(this.marketplaceId);
      console.log("Sending changes to API...");
      console.log(allMarketplacesPricings);

      // if (this.saleAvailableChecked && this.campaignMarketplaceDetailConfig) {
      //   this.campaignMarketplaceDetailConfig.salePrices = [this.saleForm.value as SalePriceDetail];
      // }

      console.log('Changes SENT');
    }
    else
      return;
  }

  openModal(event: MouseEvent, pricingType: PricingType): void {
    const buttonRect = (event.target as HTMLElement).getBoundingClientRect();

    //Array(8).fill(this.campaignPricings),

    let dataToShowInModal: any;

    switch (pricingType) {
      case PricingType.lease:
        dataToShowInModal = this.campaignPricings;
        break;
      case PricingType.loan:
        dataToShowInModal = this.campaignLoanPrices;
        break;
      case PricingType.sale:
        dataToShowInModal = (!!this.campaignSalePrices && this.campaignSalePrices.length > 0) ? this.campaignSalePrices[0] : undefined;
        break;
    }

    this.subModal = this.popupService.openPopup(`Global ${PricingType[pricingType]} pricings`,
      pricingType,
      dataToShowInModal,
      buttonRect.bottom,
      buttonRect.left
    ).subscribe({
      next: (data: any) => {
        switch (pricingType) {
          case PricingType.lease:
            this.initLeaseData(data as PricingDetail[]);
            break;
          case PricingType.loan:
            this.initLoanData(data as PricingDetail[]);
            break;
          case PricingType.sale:
            this.updateSalePrice(data as SalePriceDetail);
            break;
        }
      }
    });
  }

  private updateSalePrice(newSalePrice: SalePriceDetail): void {
    this.saleForm.patchValue({
      pricingId: newSalePrice.pricingId,
      price: newSalePrice.price,
      priceExcludingTaxes: newSalePrice.priceExcludingTaxes,
    });
  }

  checkValidData(): boolean {
    console.log(this.samePricesAsGlobals);

    if (!this.samePricesAsGlobals && !this.leaseAvailableChecked && !this.loanAvailableChecked && !this.saleAvailableChecked) {
      this.openDialog("If you check the 'Different prices for this marketplace' option you need to select at least one option of price available.");
      return false;
    }

    if (this.campaignMarketplaceDetailConfig && !this.samePricesAsGlobals) {
      if (this.leaseAvailableChecked) {
        if ((this.thereIsLeaseGlobalInfo && !this.leaseGlobalInfoChecked) || !this.thereIsLeaseGlobalInfo) {
          if (!(this.campaignMarketplaceDetailConfig.pricings && this.campaignMarketplaceDetailConfig.pricings.length > 0)) {

            console.log(this.campaignMarketplaceDetailConfig.pricings);

            this.openDialog('If you select the availabe Lease option, you need to fill at least one price.');
            return false;
          }
        }
      }

      if (this.loanAvailableChecked) {
        if ((this.thereIsLoanGlobalInfo && !this.loanGlobalInfoChecked) || !this.thereIsLoanGlobalInfo) {
          if (!(this.campaignMarketplaceDetailConfig.loanPrices && this.campaignMarketplaceDetailConfig.loanPrices.length > 0)) {
            this.openDialog('If you select the availabe Loan option, you need to fill at least one price.');
            return false;
          }
        }
      }

      if (this.saleAvailableChecked && this.thereIsSaleGlobalInfo && !this.saleGlobalInfoChecked && !this.mainForm.valid) {
        this.openDialog('Sale data is not valid.');
        return false;
      }
    }

    return true;
  }

  private initializeMarketplaceDetail() {
    //console.log("marketplaceId:" + this.marketplaceId);

    if (this.marketplaceId)
      this.campaignMarketplaceDetailConfig = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

    // console.log("campaignMarketplaceDetail: ");
    // console.log(this.campaignMarketplaceDetailConfig);

    // if (this.campaignMarketplaceDetailConfig) {
    //   this.campaignMarketplaceDetailConfig.availableFinanceModes = ['Lease', 'Sale', 'Loan'];
    //   this.mileageUnits = [{
    //     field: undefined,
    //     code: undefined,
    //     tenant: undefined,
    //     value: 'Km',
    //     id: undefined
    //   }];
    // }

    if (this.campaignMarketplaceDetailConfig) {
      console.log(this.campaignMarketplaceDetailConfig);

      // this.showLease = this.isAvailableFinanceMode(this.campaignMarketplaceDetailConfig.availableFinanceModes, 'Lease');
      // this.showLoan = this.isAvailableFinanceMode(this.campaignMarketplaceDetailConfig.availableFinanceModes, 'Loan');
      // this.showSale = this.isAvailableFinanceMode(this.campaignMarketplaceDetailConfig.availableFinanceModes, 'Sale');

      this.thereIsLeaseGlobalInfo = !!this.campaignPricings && this.campaignPricings.length > 0;
      this.thereIsLoanGlobalInfo = !!this.campaignLoanPrices && this.campaignLoanPrices.length > 0;
      this.thereIsSaleGlobalInfo = !!this.campaignSalePrices && this.campaignSalePrices.length > 0;

      if (this.campaignMarketplaceDetailConfig) {
        if (this.campaignMarketplaceDetailConfig.pricings) {
          if (this.campaignMarketplaceDetailConfig.pricings && this.campaignMarketplaceDetailConfig.pricings.length > 0) {
            {
              this.initLeaseData(this.campaignMarketplaceDetailConfig.pricings);
            }
          }
        }

        if (this.campaignMarketplaceDetailConfig.salePrices && this.campaignMarketplaceDetailConfig.salePrices.length > 0) {
          this.initSaleData(this.campaignMarketplaceDetailConfig.salePrices[0])
        }

        if (this.campaignMarketplaceDetailConfig.loanPrices) {
          if (this.campaignMarketplaceDetailConfig.loanPrices && this.campaignMarketplaceDetailConfig.loanPrices.length > 0) {
            this.initLoanData(this.campaignMarketplaceDetailConfig.loanPrices);
          }
        }
      }

      this.leaseAvailableChecked = this.campaignMarketplaceDetailConfig.leaseAvailableChecked;
      this.loanAvailableChecked = this.campaignMarketplaceDetailConfig.loanAvailableChecked;
      this.saleAvailableChecked = this.campaignMarketplaceDetailConfig.saleAvailableChecked;
      this.leaseGlobalInfoChecked = this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked;
      this.loanGlobalInfoChecked = this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked;
      this.saleGlobalInfoChecked = this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked;

      this.samePricesAsGlobals = !this.leaseAvailableChecked && !this.loanAvailableChecked && !this.saleAvailableChecked;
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

      if (this.campaignMarketplaceDetailConfig)
        this.campaignMarketplaceDetailConfig.salePrices = [salePrice];
    }
  }

  private initLeaseData(pricings: PricingDetail[] | undefined) {
    if (pricings && pricings.length > 0) {
      this.leaseForm.clear();
      pricings.forEach(price => {
        this.addFormArrayData(price, this.leaseForm);
      })

      if (this.campaignMarketplaceDetailConfig)
        this.campaignMarketplaceDetailConfig.pricings = pricings;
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

      if (this.campaignMarketplaceDetailConfig)
        this.campaignMarketplaceDetailConfig.loanPrices = pricingsLoan;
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

  // private isAvailableFinanceMode(financeModes: string[] | undefined, name: string): boolean {
  //   if (!financeModes) return false;

  //   const lowercaseFinanceModes = financeModes.map(item => item.toLowerCase());

  //   return lowercaseFinanceModes.includes(name.toLowerCase());
  // }

  private openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

  private hasModificationPermission(): boolean {
    return this.authService.hasModificationPermission();
  }
}



Y lo llamo de esta forma:

<div *ngIf="marketplacesAvailable">
    <div class="mt-3">
        <h3 *ngIf="!activeTab">
            Select a Marketplace to start the customization
        </h3>

        <nav mat-tab-nav-bar
             [tabPanel]="tabPanel">
            <a mat-tab-link
               [routerLink]="[campaignDetail.marketplaceId]"
               routerLinkActive
               #rla="routerLinkActive"
               [active]="rla.isActive"
               (click)="setActiveTab(campaignDetail.marketplaceId!)">
                {{campaignDetail.marketplaceId}}
            </a>

            <ng-container *ngFor="let marketPlace of campaignDetail?.secondaryMarketplaces">
                <a mat-tab-link
                   [routerLink]="[marketPlace.marketplaceId]"
                   routerLinkActive
                   #rla="routerLinkActive"
                   [active]="rla.isActive"
                   (click)="setActiveTab(marketPlace.marketplaceId)">
                    {{marketPlace.marketplaceId}}
                </a>
            </ng-container>
        </nav>

        <mat-tab-nav-panel #tabPanel
                           class="col-xl-11 col-lg-10 col-md-12 col-sm-12 col-xs-12">
            <div class="tab-content">
                <router-outlet>
                    <pm-marketplace-pricings [marketplaceId]="activeTab"
                                         [campaignPricings]="campaignDetail.pricings"
                                         [campaignSalePrices]="campaignDetail.salePrices"
                                         [campaignLoanPrices]="campaignDetail.loanPrices"
                                         [mileageUnits]="mileageUnits"></pm-marketplace-pricings>
                </router-outlet>
            </div>
        </mat-tab-nav-panel>
    </div>
</div>


El problema es que si dejo de pasarle los parámetros a <pm-marketplace-pricings> e intento obtener los datos en el ngOnInit a través de this.route.parent?.parent?.data.subscribe no carga nada