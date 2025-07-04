import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { combineLatestWith, Observable, of, Subscription, tap } from 'rxjs';
import { CampaignDetail, CampaignMarketplaceDetail, LoanDetail, PricingDetail, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { MarketPricingsService } from '../market-pricings.service';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { CanComponentDeactivate } from 'src/app/images-modification/images-modification.guard';
import { AuthService } from 'src/app/core/auth.service';
import { PopupService } from '../popup-global-info/popup-service.service';
import { ActivatedRoute, Data } from '@angular/router';
import { CampaignDetailResolved } from 'src/app/campaign-modification/CampaignDetailResolved';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { TabType } from 'src/app/campaign-modification/campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { decimalValidator } from 'src/app/shared/validators/decimal-validator';
import { EnumDataType } from 'src/app/enums/enumDataType';
import { PricingService } from '../../pricing-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { MarketplaceComponentBaseComponent } from 'src/app/campaign-modification/marketplaceComponentBase';

@Component({
  selector: 'pm-marketplace-pricings',
  templateUrl: './marketplace-pricings.component.html',
  styleUrls: ['./marketplace-pricings.component.css']
})
export class MarketplacePricingsComponent extends MarketplaceComponentBaseComponent implements OnInit, OnDestroy, CanComponentDeactivate {
  marketplaceId: string | undefined;
  campaignLeasePricings: PricingDetail[] | undefined;
  campaignSalePrices: SalePriceDetail[] | undefined;
  campaignLoanPrices: LoanDetail[] | undefined;
  campaignDetail!: CampaignDetail;
  campaignDetailResolved: CampaignDetailResolved | undefined;

  campaignMarketplaceDetailConfig: CampaignMarketplaceDetailConfig | undefined;
  PricingType = PricingType;
  mainForm!: FormGroup;
  mileageUnits: MasterData[] = [];
  vat: number = 0;
  currency: string = '';

  panelLeasePrices: boolean = true;
  panelLoanPrices: boolean = true;
  panelSalePrice: boolean = true;

  samePricesAsGlobals: boolean = true;
  disabled = false;
  subConfirmDialog: Subscription | undefined;
  subLease: Subscription | undefined;
  subLoan: Subscription | undefined;
  subSale: Subscription | undefined;
  subModal: Subscription | undefined;
  subSubmit: Subscription | undefined;
  subSubmitDelete: Subscription | undefined;
  subResolvedData: Subscription | undefined;
  currentType: EnumDataType = EnumDataType.Pricing;
  draft = false;

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private popupService: PopupService,
    private pricingModificationService: PricingService,
    private route: ActivatedRoute,
    private marketPricingsService: MarketPricingsService,
    dialog: MatDialog
  ) {
    super(dialog);

  }



  ngOnInit(): void {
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
        type: [null],
        vat: [null],
      }),
    });


    let data = this.route.parent?.parent?.parent?.data ?? of([]);
    this.route.paramMap.pipe(combineLatestWith(data))
      .subscribe(([params, parentData]) => {
        this.campaignDetailResolved = (parentData as Data)['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved) {
          if (this.campaignDetailResolved.error) {
            this.openDialog(this.campaignDetailResolved.error);
          }
          else {
            if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail) {
              this.campaignDetail = this.campaignDetailResolved.campaignDetail;
              this.draft = this.campaignDetail.draft;
              this.campaignLeasePricings = this.campaignDetail.pricings;
              this.campaignLoanPrices = this.campaignDetail.loanPrices;
              this.campaignSalePrices = this.campaignDetail.salePrices;
              this.vat = this.campaignDetail.vat;
              this.currency = this.campaignDetail.currency;
              if (this.campaignDetailResolved?.masterData) {
                let masterData = this.campaignDetailResolved?.masterData;
                let myMasterData = masterData[TabType.Metadata];
                this.mileageUnits = myMasterData.filter(p => p.field === FieldType[FieldType.mileage_unit_of_measure]);
              }
            }
            this.marketPricingsService.setAllMarketplacePrices(this.campaignDetail.campaignMarketplaces, this.campaignDetail.pricings, this.campaignDetail.salePrices, this.campaignDetail.loanPrices);
          }
        }
        //Do it after setting the global campaign info
        const marketplaceIdParam = params.get('marketplaceId');
        if (marketplaceIdParam) {
          this.marketplaceId = marketplaceIdParam;
          this.initializeMarketplaceDetail();
          this.mainForm.markAsPristine();
        }
      })

    this.subLease = this.mainForm.get("lease")?.valueChanges.subscribe((pricings: PricingDetail[]) => {
      if (this.marketplaceId) {
        this.marketPricingsService.setLeasePrices(this.marketplaceId, pricings);
        this.mainForm.markAsDirty();
      }
    });

    this.subLoan = this.mainForm.get("loan")?.valueChanges.subscribe((pricings: PricingDetail[]) => {
      if (this.marketplaceId) {
        this.marketPricingsService.setLoanPrices(this.marketplaceId, pricings);
        this.mainForm.markAsDirty();
      }
    });

    this.subSale = this.mainForm.get("sale")?.valueChanges.subscribe((pricings: SalePriceDetail[]) => {
      if (this.marketplaceId) {
        this.marketPricingsService.setSalePrices(this.marketplaceId, pricings);
        this.mainForm.markAsDirty();
      }
    });
    if (!this.authService.hasModificationPermission()) {
      this.disabled = true;
    }
  }
  private persistCampaignResolvedPricings(leasePricesParam: PricingDetail[] | undefined,
    salePricesParam: SalePriceDetail[] | undefined,
    loanPricesParam: LoanDetail[] | undefined,
    availableFinanceModesParam: string[] | undefined) {
    if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail) {
      if (this.campaignDetailResolved.campaignDetail.campaignMarketplaces && this.campaignDetailResolved.campaignDetail.campaignMarketplaces?.length > 0) {
        var cm = this.campaignDetailResolved.campaignDetail.campaignMarketplaces?.find(p => p.marketplaceId == this.marketplaceId);
        if (cm) {
          cm.loanPrices = [...loanPricesParam ?? []];
          cm.salePrices = [...salePricesParam ?? []];
          cm.pricings = [...leasePricesParam ?? []];
          cm.availableFinanceModes = [...availableFinanceModesParam ?? []];
        } else {
          var cmd = new CampaignMarketplaceDetail();
          cmd.loanPrices = [...loanPricesParam ?? []];
          cmd.salePrices = [...salePricesParam ?? []];
          cmd.pricings = [...leasePricesParam ?? []];
          cmd.availableFinanceModes = [...availableFinanceModesParam ?? []];
          this.campaignDetailResolved.campaignDetail.campaignMarketplaces.push(cmd);
        }
      } else {
        var cmd = new CampaignMarketplaceDetail();
        cmd.loanPrices = [...loanPricesParam ?? []];
        cmd.salePrices = [...salePricesParam ?? []];
        cmd.pricings = [...leasePricesParam ?? []];
        cmd.availableFinanceModes = [...availableFinanceModesParam ?? []];
        cmd.marketplaceId = this.marketplaceId;
        this.campaignDetailResolved.campaignDetail.campaignMarketplaces = [cmd];
      }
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

    if (this.subSubmit)
      this.subSubmit.unsubscribe();

    if (this.subSubmitDelete)
      this.subSubmitDelete.unsubscribe();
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

  //Available finance modes checks
  onLeaseAvailableChange(event: any) {
    this.resetStatus(PricingType.lease);
    this.mainForm.markAsDirty();
    if (this.campaignMarketplaceDetailConfig) {
      this.campaignMarketplaceDetailConfig.leaseAvailableChecked = event.checked;
      let pricingsDetail: CampaignMarketplaceDetailConfig | undefined;

      if (this.marketplaceId) {
        pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

        this.marketPricingsService.setLeaseAvailableChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.leaseAvailableChecked);

        if (pricingsDetail && pricingsDetail.pricings && pricingsDetail.pricings.length > 0)
          this.initLeaseData(pricingsDetail.pricings, true);
        else
          this.initLeaseData(this.campaignLeasePricings, true);
      }

      if (!event.checked) {
        this.leaseForm.clear();
        if (this.campaignMarketplaceDetailConfig)
          this.campaignMarketplaceDetailConfig.pricings = undefined;
      }
      this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked = true;
      if (this.marketplaceId)
        this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked);
    }
  }

  onSaleAvailableChange(event: any) {
    this.resetStatus(PricingType.sale);
    this.mainForm.markAsDirty();
    if (this.campaignMarketplaceDetailConfig) {
      this.campaignMarketplaceDetailConfig.saleAvailableChecked = event.checked;
      let pricingsDetail: CampaignMarketplaceDetailConfig | undefined;

      if (this.marketplaceId) {
        pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

        this.marketPricingsService.setSaleAvailableChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleAvailableChecked);
      }

      if (pricingsDetail && pricingsDetail.salePrices && pricingsDetail.salePrices.length > 0)
        this.initSaleData(pricingsDetail.salePrices, true);
      else
        this.initSaleData(this.campaignSalePrices, true);

      if (!event.checked) {
        this.saleForm.clear();
        if (this.campaignMarketplaceDetailConfig)
          this.campaignMarketplaceDetailConfig.salePrices = undefined;
      }
      this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = true;
      if (this.marketplaceId)
        this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked);
    }
  }

  onLoanAvailableChange(event: any) {
    this.resetStatus(PricingType.loan);
    this.mainForm.markAsDirty();
    if (this.campaignMarketplaceDetailConfig) {
      this.campaignMarketplaceDetailConfig.loanAvailableChecked = event.checked;
      let pricingsDetail: CampaignMarketplaceDetailConfig | undefined;

      if (this.marketplaceId) {
        pricingsDetail = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

        this.marketPricingsService.setLoanAvailableChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.loanAvailableChecked);
      }

      if (pricingsDetail && pricingsDetail.loanPrices && pricingsDetail.loanPrices.length > 0)
        this.initLoanData(pricingsDetail.loanPrices, true);
      else
        this.initLoanData(this.campaignLoanPrices, true);

      if (!event.checked) {
        this.loanForm.clear();
        if (this.campaignMarketplaceDetailConfig)
          this.campaignMarketplaceDetailConfig.loanPrices = undefined;
      }
      this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked = true;
      if (this.marketplaceId)
        this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked);
    }
  }

  //Use globalinfo checks
  onShowLeaseGlobalInfoChange(event: any) {
    this.resetStatus(PricingType.lease);
    if (this.campaignMarketplaceDetailConfig) {
      if (event.checked) {
        if (this.campaignMarketplaceDetailConfig?.pricings && this.campaignMarketplaceDetailConfig?.pricings.length > 0) {
          this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, lease prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
            if (response) {
              this.mainForm.markAsDirty();
              this.initLeaseData(this.campaignLeasePricings, true);
            }
            else {
              event.source.checked = false;
              this.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked = false;
              return;
            }
          });
        }
        else
          this.initLeaseData(this.campaignLeasePricings, true);
      }
      else
        this.initLeaseData(undefined, true);

      this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked = event.checked;

      if (this.marketplaceId)
        this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked);
    }
  }

  onShowSaleGlobalInfoChange(event: any) {
    this.resetStatus(PricingType.sale);
    if (this.campaignMarketplaceDetailConfig) {
      if (event.checked) {
        if (this.campaignMarketplaceDetailConfig?.salePrices && this.campaignMarketplaceDetailConfig?.salePrices.length > 0) {
          this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, sale prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
            if (response) {
              this.mainForm.markAsDirty();
              this.initSaleData(this.campaignSalePrices, true);
            }
            else {
              event.source.checked = false;
              this.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked = false;
              return;
            }
          });
        }
        else
          this.initSaleData(this.campaignSalePrices, true);
      }
      else
        this.initSaleData(undefined, true);

      this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = event.checked;

      if (this.marketplaceId)
        this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked);
    }
  }

  onShowLoanGlobalInfoChange(event: any) {
    this.resetStatus(PricingType.loan);
    if (this.campaignMarketplaceDetailConfig) {
      if (event.checked) {
        if (this.campaignMarketplaceDetailConfig?.loanPrices && this.campaignMarketplaceDetailConfig?.loanPrices.length > 0) {
          this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, loan prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?', 'Continue', true).subscribe((response) => {
            if (response) {
              this.initLoanData(this.campaignLoanPrices, true);
              this.mainForm.markAsDirty();
            }
            else {
              event.source.checked = false;
              this.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked = false;
              return;
            }
          });
        }
        else
          this.initLoanData(this.campaignLoanPrices, true);
      }
      else
        this.initLoanData(undefined, true);

      this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked = event.checked;

      if (this.marketplaceId)
        this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked);
    }
  }

  onUseGlobal(useGlobal: boolean) {
    if (useGlobal) {
      //Reset others checks
      this.campaignMarketplaceDetailConfig!.leaseAvailableChecked = false;
      this.campaignMarketplaceDetailConfig!.loanAvailableChecked = false;
      this.campaignMarketplaceDetailConfig!.saleAvailableChecked = false;

      this.onLeaseAvailableChange(false);
      this.onLoanAvailableChange(false);
      this.onSaleAvailableChange(false);
    }
    this.samePricesAsGlobals = useGlobal;
  }

  onSubmit(): void {
    if (!this.marketplaceId) return;

    if (this.checkValidData()) {
      const allMarketplacesPricings = this.marketPricingsService.getCampaignMarketplaceModify(this.marketplaceId);

      if (this.samePricesAsGlobals) {
        this.subSubmitDelete = this.pricingModificationService.deletePricings(this.campaignDetail.id!, this.marketplaceId, this.campaignDetail.countrySource!, true, this.draft).subscribe({
          next: (data) => {
            let reload = false;

            reload = this.handleApiResponse(data, this.mainForm, 'pricing');

            if (reload)
              this.persistCampaignResolvedPricings(undefined, undefined, undefined, undefined);
          },
          error: (error: EntityTrackerError) => this.openDialog(error.message ?? '')
        });
      }
      else {
        if (allMarketplacesPricings) {
          this.subSubmit = this.pricingModificationService.updatePricings(this.campaignDetail.id!, this.marketplaceId, allMarketplacesPricings, this.campaignDetail.countrySource!, this.draft).subscribe({
            next: (data) => {
              let reload = false;

              reload = this.handleApiResponse(data, this.mainForm, 'pricing');

              if (reload && this.marketplaceId) {
                const allMarketplacesPricings = this.marketPricingsService.getCampaignMarketplaceModify(this.marketplaceId);
                if (allMarketplacesPricings) {
                  this.persistCampaignResolvedPricings(allMarketplacesPricings.pricings, allMarketplacesPricings.salePrices, allMarketplacesPricings.loanPrices, allMarketplacesPricings.availableFinanceModes);
                }
                else {
                  this.persistCampaignResolvedPricings(undefined, undefined, undefined, undefined);
                }
              }
            },
            error: (error: EntityTrackerError) => this.openDialog(error.message ?? '')
          });
        }
      }
    }
    else
      return;
  }
  //Modal to close global information
  openModal(event: MouseEvent, pricingType: PricingType): void {
    const buttonRect = (event.target as HTMLElement).getBoundingClientRect();

    let dataToShowInModal: any;

    switch (pricingType) {
      case PricingType.lease:
        dataToShowInModal = this.campaignLeasePricings;
        break;
      case PricingType.loan:
        dataToShowInModal = this.campaignLoanPrices;
        break;
      case PricingType.sale:
        dataToShowInModal = this.campaignSalePrices;
        break;
    }

    this.subModal = this.popupService.openPopup(`Global ${PricingType[pricingType]} pricings`,
      pricingType,
      dataToShowInModal,
      150,
      buttonRect.left
    ).subscribe({
      next: (data: any) => {
        this.resetStatus(pricingType);

        switch (pricingType) {
          case PricingType.lease:
            this.initLeaseData(data as PricingDetail[], true);
            break;
          case PricingType.loan:
            this.initLoanData(data as PricingDetail[], true);
            break;
          case PricingType.sale:
            this.initSaleData(data as SalePriceDetail[], true);
            break;
        }
      }
    });
  }

  private checkValidData(): boolean {
    if (this.campaignMarketplaceDetailConfig) {
      console.log(this.samePricesAsGlobals);

      if (!this.samePricesAsGlobals && !this.campaignMarketplaceDetailConfig.leaseAvailableChecked && !this.campaignMarketplaceDetailConfig.loanAvailableChecked && !this.campaignMarketplaceDetailConfig.saleAvailableChecked) {
        this.openDialog("If you check the 'Different prices for this marketplace' option you need to select at least one option of price available.");
        return false;
      }

      if (this.campaignMarketplaceDetailConfig && !this.samePricesAsGlobals) {
        if (this.campaignMarketplaceDetailConfig.leasePricingNeeded) {
          this.openDialog('If you select the available Lease option, you need to fill at least one price.');
          return false;
        }

        if (this.campaignMarketplaceDetailConfig.loanPricingNeeded) {
          this.openDialog('If you select the available Loan option, you need to fill at least one price.');
          return false;
        }

        if (this.campaignMarketplaceDetailConfig.salePricingNeeded || (this.campaignMarketplaceDetailConfig.checkSalePricingValid && !this.mainForm.get('sale')?.valid)) {
          this.openDialog('Sale data is not valid.');
          return false;
        }
      }

      return true;
    }
    return false;
  }

  private initializeMarketplaceDetail() {
    if (this.marketplaceId)
      this.campaignMarketplaceDetailConfig = this.marketPricingsService.getMarkeplacePricesDetailConfig(this.marketplaceId);

    if (this.campaignMarketplaceDetailConfig) {

      this.samePricesAsGlobals = !this.campaignMarketplaceDetailConfig.leaseAvailableChecked
        && !this.campaignMarketplaceDetailConfig.loanAvailableChecked
        && !this.campaignMarketplaceDetailConfig.saleAvailableChecked;

      //When init, if there are no pricing use global to show them in the pricings controls -> send info to form
      if (this.campaignMarketplaceDetailConfig.leaseDisabled) {
        this.initLeaseData(this.campaignLeasePricings, false);
      } else {
        this.initLeaseData(this.campaignMarketplaceDetailConfig.customLeasePricings, false);
      }

      if (this.campaignMarketplaceDetailConfig.saleDisabled) {
        this.initSaleData(this.campaignSalePrices, false);
      } else {
        this.initSaleData(this.campaignMarketplaceDetailConfig.salePrices, false)
      }

      if (this.campaignMarketplaceDetailConfig.loanDisabled) {
        this.initLoanData(this.campaignLoanPrices, false);
      } else {
        this.initLoanData(this.campaignMarketplaceDetailConfig.loanPrices, false);
      }
    }
  }

  //Patch form and if there is data, include it in the config
  private initSaleData(pricings: SalePriceDetail[] | undefined, setConfig: boolean = false) {
    let copyOfPricings = pricings ? [...pricings] : [];
    if (copyOfPricings && copyOfPricings.length > 0) {
      this.saleForm.clear();
      copyOfPricings.forEach(price => {
        this.addFormArraySaleData(price, this.saleForm);
      })
      if (setConfig) {
        if (pricings && pricings.length > 0) {
          this.campaignMarketplaceDetailConfig!.SetSalePrices(copyOfPricings);
        } else {
          this.campaignMarketplaceDetailConfig!.CleanSalePrices();
        }
      }
    }
    else {
      this.saleForm.clear();
    }
  }

  private initLeaseData(pricings: PricingDetail[] | undefined, setConfig: boolean = false) {
    var copyOfPricings = pricings ? [...pricings] : [];
    if (copyOfPricings && copyOfPricings.length > 0) {
      this.leaseForm.clear();
      copyOfPricings.forEach(price => {
        this.addFormArrayData(price, this.leaseForm);
      })
      if (setConfig) {
        if (pricings && pricings.length > 0) {
          this.campaignMarketplaceDetailConfig!.SetLeasePrices(copyOfPricings);
        } else {
          this.campaignMarketplaceDetailConfig!.CleanLeasePrices();
        }
      }
    }
    else {
      this.leaseForm.clear();
    }
  }

  private initLoanData(pricingsLoan: LoanDetail[] | undefined, setConfig: boolean = false) {
    var copyOfPricings = pricingsLoan ? [...pricingsLoan] : [];
    if (copyOfPricings && copyOfPricings.length > 0) {
      this.loanForm.clear();
      copyOfPricings.forEach(price => {
        this.addFormArrayLoanData(price, this.loanForm);
      })
      if (setConfig) {
        if (pricingsLoan && pricingsLoan.length > 0) {
          this.campaignMarketplaceDetailConfig!.SetLoanPrices(copyOfPricings);
        } else {
          this.campaignMarketplaceDetailConfig!.CleanLoanPrices();
        }
      }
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

  private addFormArraySaleData(price: SalePriceDetail, formArray: FormArray) {
    formArray.push(this.fb.group({
      pricingId: price.pricingId,
      price: price.price,
      priceExcludingTaxes: price.priceExcludingTaxes,
      type: price.type,
    }));
  }

  private addFormArrayLoanData(price: LoanDetail, formArray: FormArray) {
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

  canDeactivate(): Observable<boolean> {
    if (this.mainForm.dirty && !this.mainForm.disabled) {
      return this.openGenericConfirmDialog('Some changes are detected, if you leave you will lose them. ¿Do you want to continue?', null, false
      ).pipe(
        tap((result: boolean) => {
          if (result) {
            this.resetStatus();
          }
        })
      );
    }
    return of(true).pipe(
      tap(() => {
        if (!this.mainForm.disabled) {
          this.resetStatus();
        }
      })
    );
  }

  private openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

  private resetStatus(type?: PricingType | undefined): void {
    if (type !== undefined) {
      this.pricingModificationService.setFormStatus(FormStatus.Read, type);
      this.pricingModificationService.setCurrentPricing({ index: -1, data: undefined, type: type });
    }
    else {
      this.pricingModificationService.setFormStatus(FormStatus.Read, PricingType.lease);
      this.pricingModificationService.setCurrentPricing({ index: -1, data: undefined, type: PricingType.lease });
      this.pricingModificationService.setFormStatus(FormStatus.Read, PricingType.loan);
      this.pricingModificationService.setCurrentPricing({ index: -1, data: undefined, type: PricingType.loan });
      this.pricingModificationService.setFormStatus(FormStatus.Read, PricingType.sale);
      this.pricingModificationService.setCurrentPricing({ index: -1, data: undefined, type: PricingType.sale });
    }
  }
}
