import { Component, Input, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable, of, Subscription } from 'rxjs';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { MarketPricingsService } from '../market-pricings.service';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { CanComponentDeactivate } from 'src/app/images-modification/images-modification.guard';
import { AuthService } from 'src/app/core/auth.service';
import { PopupService } from '../popup-global-info/popup-service.service';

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

  campaignMarketplaceDetailConfig: CampaignMarketplaceDetailConfig | undefined;
  PricingType = PricingType;
  mainForm!: FormGroup;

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
  subModal: Subscription | undefined;

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private popupService: PopupService,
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

  canDeactivate(): Observable<boolean> {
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
    }

    this.leaseGlobalInfoChecked = event.checked;

    if (this.marketplaceId)
      this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.leaseGlobalInfoChecked);
  }

  onShowSaleGlobalInfoChange(event: any) {
    if (event.checked) {
      if (this.campaignMarketplaceDetailConfig?.salePrices) {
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
    }

    this.loanGlobalInfoChecked = event.checked;

    if (this.marketplaceId)
      this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.loanGlobalInfoChecked);
  }

  onSubmit(): void {
    console.log(this.campaignMarketplaceDetailConfig);
    console.log(this.marketPricingsService.getAllMarkeplacePrices());

    if (this.saleAvailableChecked && this.campaignMarketplaceDetailConfig) {
      this.campaignMarketplaceDetailConfig.salePrices = [this.saleForm.value as SalePriceDetail];
    }

    console.log('Changes SENT');
    // if (this.checkValidData()) {
    //   if (this.saleAvailableChecked && this.campaignMarketplaceDetailConfig) {
    //     this.campaignMarketplaceDetailConfig.salePrices = [this.saleForm.value as SalePriceDetail];
    //   }

    //   console.log('Changes SENT');
    // }
    // else
    //   return;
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
        console.log('El modal me dice que clone esto:');
        console.log(data);

        // switch (pricingType) {
        //   case PricingType.lease:
        //     this.marketPricingsService.setSingleLeasePrice(this.marketplaceId!, data as PricingDetail);
        //     break;
        //   case PricingType.loan:
        //     this.marketPricingsService.setSingleLoanPrice(this.marketplaceId!, data as PricingDetail);
        //     break;
        //   case PricingType.sale:
        //     this.marketPricingsService.setSalePrice(this.marketplaceId!, data as SalePriceDetail);
        //     break;
        // }
      },
      complete: () => {
        console.log('window closed');
      }
    });
  }


  private initializeMarketplaceDetail() {

    if (this.marketplaceId)
      this.campaignMarketplaceDetailConfig = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

    if (this.campaignMarketplaceDetailConfig) {
      console.log(this.campaignMarketplaceDetailConfig);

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
