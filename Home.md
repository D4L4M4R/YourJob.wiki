this.sub = this.campaignModificationFormStatusService.campaignDetailResolved$
  .subscribe(resolved => {
    if (resolved) {
      this.campaignDetailResolved = resolved;
      this.loadInitialInformation();
      this.markPristine(false);
    }
  });
