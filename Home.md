Tengo este componente en Angular:

import { Component, Input, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { combineLatestWith, Observable, of, Subscription } from 'rxjs';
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
import { ActivatedRoute, Data } from '@angular/router';
import { CampaignDetailResolved } from 'src/app/campaign-modification/CampaignDetailResolved';
import { CampaignModificationService } from 'src/app/campaign-modification/campaign-modification.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { TabType } from 'src/app/campaign-modification/campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import { EnumStatusApiCall } from 'src/app/enums/enumStatusApiCall';
import { CallAPIResult } from 'src/app/core/common';
import { decimalValidator } from 'src/app/shared/validators/decimal-validator';
import { EnumDataType } from 'src/app/enums/enumDataType';
import { PricingService } from '../../pricing-modification.service';

@Component({
  selector: 'pm-marketplace-pricings',
  templateUrl: './marketplace-pricings.component.html',
  styleUrls: ['./marketplace-pricings.component.css']
})
export class MarketplacePricingsComponent extends ComponentBase implements OnInit, OnDestroy, CanComponentDeactivate {
  marketplaceId: string | undefined;
  campaignLeasePricings: PricingDetail[] | undefined;
  campaignSalePrices: SalePriceDetail[] | undefined;
  campaignLoanPrices: PricingDetail[] | undefined;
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
  currentType : EnumDataType = EnumDataType.Pricing;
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
      sale: this.fb.group({
        pricingId: [null, [Validators.required]],
        price: [null, [Validators.required]],
        priceExcludingTaxes: [null],
        vat: [null]
      }),
      leaseForm : this.fb.group({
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
      loanForm : this.fb.group({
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
      })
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

    this.subSale = this.mainForm.get("sale")?.valueChanges.subscribe((pricing: SalePriceDetail) => {
      if (this.marketplaceId) {
        this.marketPricingsService.setSalePrice(this.marketplaceId, pricing);
        this.mainForm.markAsDirty();
      }
    });
    if(!this.authService.hasModificationPermission()){
      //this.mainForm.disable();
      this.disabled = true;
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
  get saleForm(): FormGroup {
    return this.mainForm.get('sale') as FormGroup;
  }
  //Available finance modes checks
  onLeaseAvailableChange(event: any) {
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
    this.mainForm.markAsDirty();
    if (this.campaignMarketplaceDetailConfig) {
      this.campaignMarketplaceDetailConfig.saleAvailableChecked = event.checked;

      if (this.marketplaceId) {
        this.marketPricingsService.setSaleAvailableChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleAvailableChecked);
      }

      //If sale is not available
      if (!event.checked) {
        this.initSaleData(undefined, true);
      }
      else {
        this.initSaleData(this.campaignSalePrices && this.campaignSalePrices.length > 0 ? this.campaignSalePrices[0] : undefined, true);
      }
      this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = true;
      if (this.marketplaceId)
        this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked);
    }
  }

  onLoanAvailableChange(event: any) {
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
   
    if (this.campaignMarketplaceDetailConfig) {
      //Use global info
      if (event.checked) {
        this.subConfirmDialog = this.openGenericConfirmDialog('If you ckeck this option, sale price will be removed from the marketplace and it will be replaced with the global one. Are you sure you want to continue?', 'Continue', true).subscribe((confirmAction) => {
          if (confirmAction) {
            this.saleForm.reset();
            let saleData = this.campaignSalePrices ? this.campaignSalePrices[0] : undefined;
            this.initSaleData(saleData, true);
            this.mainForm.markAsDirty();
          }
          else {
            event.source.checked = false;
            this.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked = false;           
            return;
          }
        });
      }
      else
        this.saleForm.reset();

      this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = event.checked;

      if (this.marketplaceId)
        this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked);
    }
  }

  onShowLoanGlobalInfoChange(event: any) {    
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

  onUseGlobal(useGlobal:boolean) {
     if(useGlobal){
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
      console.log(allMarketplacesPricings);

      if (this.samePricesAsGlobals) {
        this.subSubmitDelete = this.pricingModificationService.deletePricings(this.campaignDetail.id!, this.marketplaceId, this.campaignDetail.countrySource!, true).subscribe({
          next: (data) => {
            if (data) {
              if (data.status === EnumStatusApiCall.OK) {
                this.openDialog('Information sent correctly');
                this.mainForm.markAsPristine();
              } else if (data.message) {
                this.openDialog(data.message);
              } else {
                this.openDialog(`Error calling to update pricing ${data.status}`);
              }
            } else {
              this.openDialog('Information sent correctly. With no changes');
              this.mainForm.markAsPristine();
            }
          },
          error: (error: EntityTrackerError) => this.openDialog(error.message ?? '')
        });
      }
      else {
        if (allMarketplacesPricings) {
          this.subSubmit = this.pricingModificationService.updatePricings(this.campaignDetail.id!, this.marketplaceId, allMarketplacesPricings, this.campaignDetail.countrySource!).subscribe({
            next: (data) => {
              if (data) {
                if (data instanceof CallAPIResult) {
                  if (data.status === EnumStatusApiCall.OK) {
                    this.openDialog('Information sent correctly');
                    this.mainForm.markAsPristine();
                  }
                  else if (data.message) {
                    this.openDialog(data.message);
                  } else {
                    this.openDialog(`Error calling to update pricing ${data.status}`);
                  }
                } else if (typeof data ==='string') {
                  this.openDialog('Information sent correctly. '+data);
                  this.mainForm.markAsPristine();
                }
              } else {
                this.openDialog('Information sent correctly. With no changes');
                this.mainForm.markAsPristine();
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
        dataToShowInModal = (!!this.campaignSalePrices && this.campaignSalePrices.length > 0) ? this.campaignSalePrices[0] : undefined;
        break;
    }

    this.subModal = this.popupService.openPopup(`Global ${PricingType[pricingType]} pricings`,
      pricingType,
      dataToShowInModal,
      150,
      buttonRect.left
    ).subscribe({
      next: (data: any) => {
        switch (pricingType) {
          case PricingType.lease:
            this.initLeaseData(data as PricingDetail[], true);
            break;
          case PricingType.loan:
            this.initLoanData(data as PricingDetail[], true);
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
    this.campaignMarketplaceDetailConfig?.SetSalePrices([newSalePrice]);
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
        this.initSaleData(this.campaignSalePrices &&
          this.campaignSalePrices.length > 0 ? this.campaignSalePrices[0] : undefined, false);
      } else {
        this.initSaleData(this.campaignMarketplaceDetailConfig &&
          this.campaignMarketplaceDetailConfig.salePrices &&
          this.campaignMarketplaceDetailConfig.salePrices.length > 0 ? this.campaignMarketplaceDetailConfig.salePrices[0] : undefined, false)
      }

      if (this.campaignMarketplaceDetailConfig.loanDisabled) {
        this.initLoanData(this.campaignLoanPrices, false);
      } else {
        this.initLoanData(this.campaignMarketplaceDetailConfig.loanPrices, false);
      }
    }
  }
  //Patch form and if there is data, include it in the config
  private initSaleData(salePrice: SalePriceDetail | undefined, setConfig: boolean = false) {
    if (salePrice) {
      this.saleForm.patchValue({
        pricingId: salePrice.pricingId,
        price: salePrice.price,
        priceExcludingTaxes: salePrice.priceExcludingTaxes,
        vat: this.vat
      });
    } else {
      this.saleForm.reset();
    }
    if (setConfig) {
      if (salePrice) {
        this.campaignMarketplaceDetailConfig!.SetSalePrices([salePrice]);
      } else {
        this.campaignMarketplaceDetailConfig!.CleanSalePrices();
      }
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

  private initLoanData(pricingsLoan: PricingDetail[] | undefined, setConfig: boolean = false) {
    var copyOfPricings = pricingsLoan ? [...pricingsLoan] : [];
    if (copyOfPricings && copyOfPricings.length > 0) {
      this.loanForm.clear();
      copyOfPricings.forEach(price => {
        this.addFormArrayData(price, this.loanForm);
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

  canDeactivate(): Observable<boolean> {
    if (this.mainForm.dirty && !this.mainForm.disabled) {
      return this.openGenericConfirmDialog('Some changes are detected, if you leave you will lose them. ¿Do you want to continue?', null, false);
    }
    return of(true);
  }

  private openGenericConfirmDialog(message: string, textButtonAccept: string | null, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }

}

Que llama a este servicio:

import { Injectable } from '@angular/core';
import { Observable, Subject } from 'rxjs';
import { CampaignMarketplaceDetail, CampaignMarketplaceModify, PricingDetail, SalePriceDetail } from '../../campaign-detail';
import { CampaignMarketplaceDetailConfig } from './campaignMarketplaceDetailConfig';

@Injectable({
  providedIn: 'root'
})
export class MarketPricingsService {

  private marketplacesPricesConfig: CampaignMarketplaceDetailConfig[] = [];
  private marketplacesPricesConfigSubject = new Subject<CampaignMarketplaceDetailConfig[]>();
  public marketplacesPrices$: Observable<CampaignMarketplaceDetailConfig[]> = this.marketplacesPricesConfigSubject.asObservable();

  setAllMarketplacePrices(
    campaignMarketplacesDetails: CampaignMarketplaceDetail[] | undefined,
    leasePricings: PricingDetail[] | undefined,
    salePrices: SalePriceDetail[] | undefined,
    loanPrices: PricingDetail[] | undefined
  ): void {
    if (campaignMarketplacesDetails) {
      let withLoanGlobal: boolean = loanPrices!=undefined && loanPrices.length > 0;
      let withLeaseGlobal: boolean = leasePricings!==undefined && leasePricings.length > 0;
      let withCashGlobal: boolean = salePrices!==undefined && salePrices.length > 0;
      this.marketplacesPricesConfig = campaignMarketplacesDetails.map(detail => new CampaignMarketplaceDetailConfig(detail,withLeaseGlobal,withLoanGlobal,withCashGlobal));
    }
  }  
  //When form changes, set the config the new prices...
  setLeasePrices(marketplaceId: string, prices: PricingDetail[]): void {
    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPricesConfig[index].pricings = prices;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }
  //When form changes, set the config the new prices...
  setLoanPrices(marketplaceId: string, prices: PricingDetail[]): void {
    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPricesConfig[index].loanPrices = prices;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }
  //When form changes, set the config the new prices...
  setSalePrice(marketplaceId: string, price: SalePriceDetail): void {
    const index = this.marketplacesPricesConfig.findIndex(detail =>
      detail.marketplaceId == marketplaceId
    );

    if (index !== -1)
      this.marketplacesPricesConfig[index].SetSalePrices([price]);

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }
  
  setLeaseAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config) {
      config.leaseAvailableChecked = checked;

      if (!config.availableFinanceModes) {
        config.availableFinanceModes = [];
      }

      if (checked) {
        if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('lease')) {
          config.availableFinanceModes.push('lease');
        }
      } else {
        config.availableFinanceModes = config.availableFinanceModes.filter(
          item => item.toLowerCase() !== 'lease'
        );
      }
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setSaleAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config) {
      config.saleAvailableChecked = checked;

      if (!config.availableFinanceModes) {
        config.availableFinanceModes = [];
      }

      if (checked) {
        if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('sale')) {
          config.availableFinanceModes.push('sale');
        }
      } else {
        config.availableFinanceModes = config.availableFinanceModes.filter(
          item => item.toLowerCase() !== 'sale'
        );
      }
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLoanAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config) {
      config.loanAvailableChecked = checked;

      if (!config.availableFinanceModes) {
        config.availableFinanceModes = [];
      }

      if (checked) {
        if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('loan')) {
          config.availableFinanceModes.push('loan');
        }
      } else {
        config.availableFinanceModes = config.availableFinanceModes.filter(
          item => item.toLowerCase() !== 'loan'
        );
      }
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLeaseGlobalInfoChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config)
      config.leaseGlobalInfoChecked = checked;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setLoanGlobalInfoChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config)
      config.loanGlobalInfoChecked = checked;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  setSaleGlobalInfoChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config)
      config.saleGlobalInfoChecked = checked;

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }

  getMarkeplacePricesDetailConfig(marketplaceId: string): CampaignMarketplaceDetailConfig | undefined {
    const marketplaceDetail = this.marketplacesPricesConfig.find(detail =>
      detail.marketplaceId == marketplaceId
    );

    return marketplaceDetail;
  }

  getCampaignMarketplaceModify(marketplaceId: string): CampaignMarketplaceModify | undefined {
    const found = this.marketplacesPricesConfig.find(mk => mk.marketplaceId === marketplaceId);
    return found ? this.transformMarketplace(found) : undefined;
  }

  private transformMarketplace(mkc: CampaignMarketplaceDetailConfig): CampaignMarketplaceModify {
    return {
      availableFinanceModes : mkc.availableFinanceModes ? [...mkc.availableFinanceModes] : [],
      pricings: mkc.customLeasePricings?[...mkc.customLeasePricings]:undefined,
      loanPrices: mkc.customLoanPricings?[...mkc.customLoanPricings]:undefined,
      salePrices: mkc.customSalePricings?[...mkc.customSalePricings]:undefined,
      images: undefined
    };
  }
}

Y me he dado cuenta que cuando cambio de market, como cambia la ruta, se ejecuta el subscribe que hay en el ngOnInit.
El problema es que siempre ejecuta esta línea:

this.marketPricingsService.setAllMarketplacePrices(this.campaignDetail.campaignMarketplaces, this.campaignDetail.pricings, this.campaignDetail.salePrices, this.campaignDetail.loanPrices);

y me está pisando los datos.

Lo que quiero es que aunque cambie de market, me conserve la configuración que tenía. Cómo lo hago?