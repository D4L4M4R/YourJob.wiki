public replaceLastEntry(pageName: string, url: string[], criteria: any): void {
  if (this.breadcrumb.length > 0) {
    this.breadcrumb.pop();
  }
  this.breadcrumb.push({ pageName, url, criteria });
  this.setBreadcrumbIntoSessionStorage(this.breadcrumb);
}


private navigateToModificationReplacingBreadcrumb(omegaId: string): void {
  const path = '/campaignModification';
  this.breadcrumbService.replaceLastEntry(
    PageIdentifier.CampaignDetail,
    [path, omegaId],
    null
  );
}
