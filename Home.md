De este componente:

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

  checkValidData(): boolean {
    if (this.campaignMarketplaceDetailConfig) {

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
      if (setConfig && this.campaignMarketplaceDetailConfig) {
        if (pricings && pricings.length > 0) {
          this.campaignMarketplaceDetailConfig.SetSalePrices(copyOfPricings);
        } else {
          this.campaignMarketplaceDetailConfig.CleanSalePrices();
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
      if (setConfig && this.campaignMarketplaceDetailConfig) {
        if (pricings && pricings.length > 0) {
          this.campaignMarketplaceDetailConfig.SetLeasePrices(copyOfPricings);
        } else {
          this.campaignMarketplaceDetailConfig.CleanLeasePrices();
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
      if (setConfig && this.campaignMarketplaceDetailConfig) {
        if (pricingsLoan && pricingsLoan.length > 0) {
          this.campaignMarketplaceDetailConfig.SetLoanPrices(copyOfPricings);
        } else {
          this.campaignMarketplaceDetailConfig.CleanLoanPrices();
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

Tengo estos tests:

import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { MarketplacePricingsComponent } from './marketplace-pricings.component';
import { FormGroup } from '@angular/forms';
import { By } from '@angular/platform-browser';
import { of, throwError } from 'rxjs';
import { MarketPricingsService } from '../market-pricings.service';
import { ActivatedRoute } from '@angular/router';
import { MatRadioButton } from '@angular/material/radio';
import { PricingOrchestratorComponent } from '../../pricing-orchestrator/pricing-orchestrator.component';
import { PricingEditComponent } from '../../pricing-orchestrator/pricing-edit/pricing-edit.component';
import { PricingListComponent } from '../../pricing-orchestrator/pricing-list/pricing-list.component';
import { CustomizationSameDifferentComponent } from 'src/app/campaign-modification/controls/customization-same-different/customization-same-different.component';
import { SalePriceComponent } from '../../sale-price/sale-price.component';
import { PricingService } from '../../pricing-modification.service';
import { TabType } from 'src/app/campaign-modification/campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { PricingType } from 'src/app/enums/pricingType';
import { ComponentTestBase } from 'src/app/testing/componentTestBase';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MatDialog } from '@angular/material/dialog';
import { CampaignMarketplaceDetailConfig } from '../campaignMarketplaceDetailConfig';
import { CampaignMarketplaceDetail, LoanDetail, PricingDetail, SalePriceDetail } from 'src/app/campaign-modification/campaign-detail';
import { FactoryData } from 'src/app/testing/factoryData';

describe('MarketplacePricingsComponent', () => {
  let component: MarketplacePricingsComponent;
  let mockPricingService: jasmine.SpyObj<PricingService>;
  let fixture: ComponentFixture<MarketplacePricingsComponent>;
  let mockMarketPricingsService: any;
  let dialogSpy: any;
  beforeEach(async () => {

    mockMarketPricingsService = jasmine.createSpyObj('PricingService', [
      'getMarkeplacePricesDetailConfig', 'setLeaseAvailableChecked', 'setLoanAvailableChecked', 'setSaleAvailableChecked',
      'setLeaseGlobalInfoChecked', 'setLoanGlobalInfoChecked', 'setSaleGlobalInfoChecked',
      'setAllMarketplacePrices', 'setLeasePrices', 'setSalePrices', 'setLoanPrices', 'getCampaignMarketplaceModify'
    ]);
    mockMarketPricingsService.getMarkeplacePricesDetailConfig.and.returnValue(
      new CampaignMarketplaceDetailConfig({
        marketplaceId: '',
        status: '',
        publicationDate: undefined,
        cancelDate: undefined,
        errorDetail: '',
        externalId: undefined,
        pricings: [{} as PricingDetail],
        salePrices: [{} as SalePriceDetail],
        loanPrices: [{} as LoanDetail],
        images: [],
        availableFinanceModes: [],
        metadata: []
      } as CampaignMarketplaceDetail, true, true, true));
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(of({}));

    const activatedRouteStub = {
      paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
      parent: {
        parent: {
          parent: {
            data: of({
              resolvedData: {
                campaignDetail : FactoryData.createCampaignDetail(),
                masterData: {
                  [TabType.Metadata]: [
                    {
                      field: FieldType[FieldType.mileage_unit_of_measure],
                      code: 'KM',
                      tenant: 'any',
                      value: 'Kilómetros',
                      id: '1'
                    }
                  ]
                }
              }
            })
          }
        }
      }
    };

    mockPricingService = jasmine.createSpyObj('PricingService', [
      'updatePricings', 'deletePricings', 'setFormStatus', 'setCurrentPricing'
    ]);
    mockPricingService.updatePricings.and.returnValue(of({}));
    mockPricingService.deletePricings.and.returnValue(of({}));

    ComponentTestBase.configureTestingModule(
      [MarketplacePricingsComponent, PricingOrchestratorComponent, PricingEditComponent, PricingListComponent, CustomizationSameDifferentComponent,
        SalePriceComponent],
      [
        {
          provide: PricingService,
          useValue: mockPricingService
        },
        { provide: MarketPricingsService, useValue: mockMarketPricingsService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
      ]
    );
    dialogSpy = TestBed.inject(MatDialog);
    fixture = TestBed.createComponent(MarketplacePricingsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should show the options (div with class "containerColumns") when click on radio button "customized"', () => {
    expect(component.samePricesAsGlobals).toBeTrue();

    const radioButtons = fixture.debugElement.queryAll(By.directive(MatRadioButton));
    expect(radioButtons.length).toBeGreaterThan(0);

    let customizedRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'customized'
    );

    expect(customizedRadio).toBeTruthy();

    customizedRadio?.triggerEventHandler('change', { value: 'customized', source: { checked: false } });
    fixture.detectChanges();

    const toggleOptions = fixture.debugElement.query(By.css(".containerColumns"));
    expect(toggleOptions).toBeTruthy();
  });

  it('should mantain the options (div with class "containerColumns") when click on radio button "globals" and cancel the confirm dialog', () => {
    component.samePricesAsGlobals = false;
    expect(component.samePricesAsGlobals).toBeFalse();

    const radioButtons = fixture.debugElement.queryAll(By.directive(MatRadioButton));
    expect(radioButtons.length).toBeGreaterThan(0);

    let globalRadio = radioButtons.find(rb =>
      rb.nativeElement.getAttribute('value') === 'globals'
    );

    expect(globalRadio).toBeTruthy();

    globalRadio?.triggerEventHandler('change', { value: 'globals', source: { checked: false } });
    fixture.detectChanges();

    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));

    const toggleOptions = fixture.debugElement.query(By.css(".containerColumns"));
    expect(toggleOptions).toBeTruthy();
  });


  it('should initialize form on ngOnInit', () => {
    component.ngOnInit();
    expect(component.mainForm).toBeDefined();
    expect(component.mainForm.get('lease')).toBeTruthy();
    expect(component.mainForm.get('loan')).toBeTruthy();
    expect(component.mainForm.get('sale')).toBeTruthy();
  });

  it('should clear leaseForm when leaseAvailable is unchecked', () => {
    spyOn(component.leaseForm, 'clear').and.callThrough();

    component.onLeaseAvailableChange({ checked: false });

    expect(component.leaseForm.clear).toHaveBeenCalled();
    expect(component.campaignMarketplaceDetailConfig?.leaseAvailableChecked).toBeFalse();
  });

  it('should clear loanForm when loanAvailable is unchecked', () => {
    spyOn(component.loanForm, 'clear').and.callThrough();

    component.onLoanAvailableChange({ checked: false });

    expect(component.loanForm.clear).toHaveBeenCalled();
    expect(component.campaignMarketplaceDetailConfig?.loanAvailableChecked).toBeFalse();
  });

  it('should clear saleForm when saleAvailable is unchecked', () => {
    spyOn(component.saleForm, 'clear').and.callThrough();

    component.onSaleAvailableChange({ checked: false });

    expect(component.saleForm.clear).toHaveBeenCalled();
    expect(component.campaignMarketplaceDetailConfig?.saleAvailableChecked).toBeFalse();
  });

  it('should open confirm dialog on canDeactivate if form is dirty', fakeAsync(() => {
    component.mainForm.markAsDirty();
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));

    let result = false;
    component.canDeactivate().subscribe(r => result = r);
    tick();

    expect(component['openGenericConfirmDialog']).toHaveBeenCalled();
    expect(result).toBeTrue();
  }));

  it('should update existing marketplace in persistCampaignResolvedPricings', () => {
    component.marketplaceId = '123';
    component.campaignDetailResolved = {
      campaignDetail: {
        campaignMarketplaces: [{ marketplaceId: '123' }],
      }
    } as any;

    const lease = [{ pricingId: 'p1' }] as any;
    const loan = [{ pricingId: 'l1' }] as any;
    const sale = [{ pricingId: 's1' }] as any;
    const financeModes = ['Lease', 'Loan'];

    (component as any).persistCampaignResolvedPricings(lease, sale, loan, financeModes);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces;

    expect(cms).not.toBeUndefined();
    expect(cms?.length).toBeGreaterThan(0);

    const cm = cms![0];

    expect(cm.loanPrices).toEqual(loan);
    expect(cm.salePrices).toEqual(sale);
    expect(cm.pricings).toEqual(lease);
    expect(cm.availableFinanceModes).toEqual(financeModes);
  });

  it('should add new marketplace in persistCampaignResolvedPricings if not found', () => {
    component.marketplaceId = '999';
    component.campaignDetailResolved = {
      campaignDetail: {
        campaignMarketplaces: []
      }
    } as any;

    const lease = [{ pricingId: 'p1' }] as any;

    (component as any).persistCampaignResolvedPricings(lease, undefined, undefined, undefined);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces;

    expect(cms).not.toBeUndefined();
    expect(cms?.length).toBeGreaterThan(0);

    const cm = cms![0];

    expect(cm.marketplaceId).toBe('999');
    expect(cm.pricings).toEqual(lease);
  });

  it('should create campaignMarketplaces array if undefined in persistCampaignResolvedPricings', () => {
    component.marketplaceId = 'xyz';
    component.campaignDetailResolved = {
      campaignDetail: {}
    } as any;

    const sale = [{ pricingId: 's1' }] as any;

    (component as any).persistCampaignResolvedPricings(undefined, sale, undefined, undefined);

    const cms = component.campaignDetailResolved!.campaignDetail!.campaignMarketplaces;

    expect(cms).not.toBeUndefined();
    expect(cms?.length).toBeGreaterThan(0);

    const cm = cms![0];

    expect(cm.marketplaceId).toBe('xyz');
    expect(cm.salePrices).toEqual(sale);
  });

  it('should apply global lease info if confirmed in onShowLeaseGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignLeasePricings = [{ pricingId: 'globalLease' } as any];

    component.campaignMarketplaceDetailConfig!.pricings = [{ pricingId: 'old' } as PricingDetail];
    component.onShowLeaseGlobalInfoChange({ checked: true, source: {} });

    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should apply global sale info if confirmed in onShowSaleGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignSalePrices = [{ pricingId: 'globalSale' } as any];
    component.campaignMarketplaceDetailConfig!.salePrices = [{ pricingId: 'old' } as SalePriceDetail];
    component.onShowSaleGlobalInfoChange({ checked: true, source: {} });

    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should apply global loan info if confirmed in onShowLoanGlobalInfoChange', () => {
    spyOn<any>(component, 'openGenericConfirmDialog').and.returnValue(of(true));
    component.campaignLoanPrices = [{ pricingId: 'globalLoan' } as any];

    component.campaignMarketplaceDetailConfig!.loanPrices = [{ pricingId: 'old' } as LoanDetail];
    component.onShowLoanGlobalInfoChange({ checked: true, source: {} });

    expect(component.mainForm.dirty).toBeTrue();
  });

  it('should uncheck all availability flags when onUseGlobal is true', () => {
    component.campaignMarketplaceDetailConfig!.leaseAvailableChecked = true;
    component.campaignMarketplaceDetailConfig!.loanAvailableChecked = true;
    component.campaignMarketplaceDetailConfig!.saleAvailableChecked = true;

    spyOn(component, 'onLeaseAvailableChange').and.callFake((value) => {
      component.campaignMarketplaceDetailConfig!.leaseAvailableChecked = value;
    });
    spyOn(component, 'onLoanAvailableChange').and.callFake((value) => {
      component.campaignMarketplaceDetailConfig!.loanAvailableChecked = value;
    });
    spyOn(component, 'onSaleAvailableChange').and.callFake((value) => {
      component.campaignMarketplaceDetailConfig!.saleAvailableChecked = value;
    });

    component.onUseGlobal(true);

    expect(component.campaignMarketplaceDetailConfig!.leaseAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.loanAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.saleAvailableChecked).toBeFalse();

    expect(component.onLeaseAvailableChange).toHaveBeenCalledWith(false);
    expect(component.onLoanAvailableChange).toHaveBeenCalledWith(false);
    expect(component.onSaleAvailableChange).toHaveBeenCalledWith(false);
  });

  it('should return false in checkValidData if no pricing options are selected when samePricesAsGlobals is false', () => {
    component.samePricesAsGlobals = false;
    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = false;
    }

    spyOn<any>(component, 'openDialog');

    const result = component.checkValidData();

    expect(result).toBeFalse();
    expect(component['openDialog']).toHaveBeenCalledWith("If you check the 'Different prices for this marketplace' option you need to select at least one option of price available.");
  });


  it('should return false in checkValidData if leasePricingNeeded is true', () => {
    component.samePricesAsGlobals = false;
    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = true;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.SetLeasePrices([]);
    }   

    spyOn<any>(component, 'openDialog');

    const result = component.checkValidData();

    expect(result).toBeFalse();
    expect(component['openDialog']).toHaveBeenCalledWith('If you select the available Lease option, you need to fill at least one price.');
  });


  it('should return false in checkValidData if salePricingNeeded or sale form invalid', () => {
    component.samePricesAsGlobals = false;

    const invalidFormGroup = new FormGroup({});
    spyOn(component.mainForm, 'get').and.returnValue(invalidFormGroup);
    spyOnProperty(invalidFormGroup, 'valid', 'get').and.returnValue(false);

    component.samePricesAsGlobals = false;

    console.log(component.campaignMarketplaceDetailConfig);
    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = true;
      (component.campaignMarketplaceDetailConfig as any)._salePrices = [];
      component.samePricesAsGlobals = false;
    }  

    spyOn<any>(component, 'openDialog');

    const result = component.checkValidData();

    expect(result).toBeFalse();
    expect(component['openDialog']).toHaveBeenCalledWith('Sale data is not valid.');
  });


  it('should return true in checkValidData when valid configuration is provided', () => {
    component.samePricesAsGlobals = false;

    const validFormGroup = new FormGroup({});
    spyOn(component.mainForm, 'get').and.returnValue(validFormGroup);
    spyOnProperty(validFormGroup, 'valid', 'get').and.returnValue(true);

    if (component.campaignMarketplaceDetailConfig) {
      component.campaignMarketplaceDetailConfig.leaseAvailableChecked = true;
      component.campaignMarketplaceDetailConfig.loanAvailableChecked = false;
      component.campaignMarketplaceDetailConfig.saleAvailableChecked = true;
      component.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = true;
    }      

    const result = component.checkValidData();

    expect(result).toBeTrue();
  });

  it('should return early in onSubmit if marketplaceId is not defined', () => {
    component.marketplaceId = undefined;

    spyOn<any>(component, 'checkValidData');

    component.onSubmit();

    expect(component['checkValidData']).not.toHaveBeenCalled();
  });

  it('should return early from onSubmit if checkValidData returns false', () => {
    component.marketplaceId = '123';
    component.samePricesAsGlobals = true;

    spyOn(component, 'checkValidData').and.returnValue(false);

    component.onSubmit();

    expect(mockPricingService.deletePricings).not.toHaveBeenCalled();
  });

  it('should open modal with lease pricing data when pricingType is lease', () => {
    const fakeLeasePricings = [{ pricingId: 'lease1' }] as any;
    component.campaignLeasePricings = fakeLeasePricings;

    // Simula un clic (posición del botón)
    const mockEvent = {
      target: {
        getBoundingClientRect: () => ({ left: 100 })
      }
    } as unknown as MouseEvent;

    const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

    component.openModal(mockEvent, PricingType.lease);

    expect(popupSpy).toHaveBeenCalledWith(
      'Global lease pricings',
      PricingType.lease,
      fakeLeasePricings,
      150,
      100
    );
  });


  it('should open modal with loan pricing data when pricingType is loan', () => {
    const fakeLoanPricings = [{ pricingId: 'loan1' }] as any;
    component.campaignLoanPrices = fakeLoanPricings;

    const mockEvent = {
      target: {
        getBoundingClientRect: () => ({ left: 200 })
      }
    } as unknown as MouseEvent;

    const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

    component.openModal(mockEvent, PricingType.loan);

    expect(popupSpy).toHaveBeenCalledWith(
      'Global loan pricings',
      PricingType.loan,
      fakeLoanPricings,
      150,
      200
    );
  });

  it('should open modal with sale pricing data when pricingType is sale', () => {
    const fakeSalePricings = [{ pricingId: 'sale1' }] as any;
    component.campaignSalePrices = fakeSalePricings;

    const mockEvent = {
      target: {
        getBoundingClientRect: () => ({ left: 300 })
      }
    } as unknown as MouseEvent;

    const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

    component.openModal(mockEvent, PricingType.sale);

    expect(popupSpy).toHaveBeenCalledWith(
      'Global sale pricings',
      PricingType.sale,
      fakeSalePricings,
      150,
      300
    );
  });

  it('should return early if marketplaceId is not set', () => {
    component.marketplaceId = undefined;
    component.onSubmit();

    expect(mockPricingService.deletePricings).not.toHaveBeenCalled();
    expect(mockPricingService.updatePricings).not.toHaveBeenCalled();
  });

  it('should return early if checkValidData returns false', () => {
    spyOn(component, 'checkValidData').and.returnValue(false);
    component.onSubmit();

    expect(mockPricingService.deletePricings).not.toHaveBeenCalled();
    expect(mockPricingService.updatePricings).not.toHaveBeenCalled();
  });
  

  it('should call updatePricings and persist on success when samePricesAsGlobals is false and modify data exists', fakeAsync(() => {
    component.samePricesAsGlobals = false;
    var spy = spyOn(component, 'checkValidData').and.returnValue(true);
    const mockModify = {
      pricings: [],
      salePrices: [],
      loanPrices: [],
      availableFinanceModes: []
    };
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue(mockModify);
    spyOn(component as any, 'persistCampaignResolvedPricings');
    spyOn(component as any, 'handleApiResponse').and.returnValue(true);

    mockPricingService.updatePricings.and.returnValue(of({}));

    component.onSubmit();
    tick();

    expect(mockMarketPricingsService.getCampaignMarketplaceModify).toHaveBeenCalledWith('123');
    expect(mockPricingService.updatePricings).toHaveBeenCalled();
    expect(component['persistCampaignResolvedPricings']).toHaveBeenCalledWith(mockModify.pricings, mockModify.salePrices, mockModify.loanPrices, mockModify.availableFinanceModes);
  })); 

  it('should open dialog on deletePricings error', fakeAsync(() => {
    component.samePricesAsGlobals = true;
    const error = new EntityTrackerError();
    error.message = 'Error deleting';
    mockPricingService.deletePricings.and.returnValue(throwError(() => error));

    component.onSubmit();
    tick();

    expect(dialogSpy.open).toHaveBeenCalled();
  }));

  it('should open dialog on updatePricings error', fakeAsync(() => {
    component.samePricesAsGlobals = false;
    mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue({});
    const error = new EntityTrackerError();
    error.message = 'Error updating';
    mockPricingService.updatePricings.and.returnValue(throwError(() => error));

    component.onSubmit();
    tick();

    expect(dialogSpy.open).toHaveBeenCalled();
  }));

});

Y necesito cubrir:
- Del método persistCampaignResolvedPricings el else del if (cm)
- Del método onShowLeaseGlobalInfoChange todos los else
- Del método onShowSaleGlobalInfoChange todos los else
- Del método onShowLoanGlobalInfoChange todos los else