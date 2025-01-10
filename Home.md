  setLeaseAvailableChecked(marketplaceId: string, checked: boolean): void {
    const config = this.marketplacesPricesConfig.find(cfg =>
      cfg.marketplaceId == marketplaceId
    );

    if (config){
      config.leaseAvailableChecked = checked;
      if (config.availableFinanceModes?.map(item=> item.toLowerCase())?.includes('lease'))
    }

    this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);
  }