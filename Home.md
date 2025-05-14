  private navigateToModificationRemovingThisPageFromHistory(omegaId: string): void {
    let path = '/campaignModification';

    this.removeCurrentBreadcrumb();
    this.breadcrumbService.onNavigateTo(PageIdentifier.CampaignDetail, [path, omegaId], null, null);
  }

  private removeCurrentBreadcrumb(): void {
    // hack to pass the validation instanceof in the service
    const fakeBreadcrumbComponent = { __proto__: BreadcrumbComponent.prototype };
    this.breadcrumbService.goBack(fakeBreadcrumbComponent);
  }