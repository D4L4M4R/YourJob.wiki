onShowLeaseGlobalInfoChange(event: any) {
  this.resetStatus(PricingType.lease);
  if (!this.campaignMarketplaceDetailConfig) return;

  if (event.checked) {
    if (this.campaignMarketplaceDetailConfig?.pricings && this.campaignMarketplaceDetailConfig?.pricings.length > 0) {
      this.subConfirmDialog = this.openGenericConfirmDialog(
        'If you ckeck this option, lease prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?',
        'Continue',
        true
      ).subscribe((response) => {
        if (response) {
          this.mainForm.markAsDirty();
          this.initLeaseData(this.campaignLeasePricings, true);
          this.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked = true;
        } else {
          event.source.checked = false;
          this.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked = false;
        }
        if (this.marketplaceId)
          this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig!.leaseGlobalInfoChecked);
      });
      return; // IMPORTANTE: no seguir para no pisar el valor
    } else {
      this.initLeaseData(this.campaignLeasePricings, true);
      this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked = true;
    }
  } else {
    this.initLeaseData(undefined, true);
    this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked = false;
  }

  if (this.marketplaceId)
    this.marketPricingsService.setLeaseGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.leaseGlobalInfoChecked);
}

onShowSaleGlobalInfoChange(event: any) {
  this.resetStatus(PricingType.sale);
  if (!this.campaignMarketplaceDetailConfig) return;

  if (event.checked) {
    if (this.campaignMarketplaceDetailConfig?.salePrices && this.campaignMarketplaceDetailConfig?.salePrices.length > 0) {
      this.subConfirmDialog = this.openGenericConfirmDialog(
        'If you ckeck this option, sale prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?',
        'Continue',
        true
      ).subscribe((response) => {
        if (response) {
          this.mainForm.markAsDirty();
          this.initSaleData(this.campaignSalePrices, true);
          this.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked = true;
        } else {
          event.source.checked = false;
          this.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked = false;
        }
        if (this.marketplaceId)
          this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig!.saleGlobalInfoChecked);
      });
      return;
    } else {
      this.initSaleData(this.campaignSalePrices, true);
      this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = true;
    }
  } else {
    this.initSaleData(undefined, true);
    this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked = false;
  }

  if (this.marketplaceId)
    this.marketPricingsService.setSaleGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.saleGlobalInfoChecked);
}

onShowLoanGlobalInfoChange(event: any) {
  this.resetStatus(PricingType.loan);
  if (!this.campaignMarketplaceDetailConfig) return;

  if (event.checked) {
    if (this.campaignMarketplaceDetailConfig?.loanPrices && this.campaignMarketplaceDetailConfig?.loanPrices.length > 0) {
      this.subConfirmDialog = this.openGenericConfirmDialog(
        'If you ckeck this option, loan prices will be removed from the marketplace and replaces with the global ones. Are you sure you want to continue?',
        'Continue',
        true
      ).subscribe((response) => {
        if (response) {
          this.initLoanData(this.campaignLoanPrices, true);
          this.mainForm.markAsDirty();
          this.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked = true;
        } else {
          event.source.checked = false;
          this.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked = false;
        }
        if (this.marketplaceId)
          this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig!.loanGlobalInfoChecked);
      });
      return;
    } else {
      this.initLoanData(this.campaignLoanPrices, true);
      this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked = true;
    }
  } else {
    this.initLoanData(undefined, true);
    this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked = false;
  }

  if (this.marketplaceId)
    this.marketPricingsService.setLoanGlobalInfoChecked(this.marketplaceId, this.campaignMarketplaceDetailConfig.loanGlobalInfoChecked);
}
