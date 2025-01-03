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
      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.pricings = pricings;
    });
}
	
private initLeaseData(pricings: PricingDetail[] | undefined) {
    if (pricings && pricings.length > 0) {
      this.leaseForm.reset();
      pricings.forEach(price => {
        this.addFormArrayData(price, this.leaseForm);
      })

      if (this.campaignMarketplaceDetail)
        this.campaignMarketplaceDetail.pricings = pricings;
    }
    else {
      this.leaseForm.reset();
    }
  }