this.subRefresh = this.campaignModificationFormStatusService.refresh$
  .subscribe(() => {
    this.loadInitialInformation();
    this.markPristine(false); // o true si quieres resetear cambios
  });
