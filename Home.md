refresh(): void {
  if (!this.campaignDetail?.id) return;

  const isDraft = this.route.parent?.url.some(segment => segment.path === 'drafts') ?? false;

  this.campaignService
    .fetchData(this.campaignDetail.id, isDraft)
    .pipe(
      map((response: { campaign: CampaignDetail; masterData: Record<TabType, MasterData[]> }) =>
        this.mapper.mapCampaignDetailToResolved(response)
      )
    )
    .subscribe({
      next: (resolvedData) => {
        this.globalData = resolvedData;
        this.campaignDetail = resolvedData.campaignDetail;

        this.correctCampaignStatus =
          this.campaignDetail?.campaignStatus === CarStatusTypes[CarStatusTypes.Published] &&
          this.campaignDetail.campaignMarketplaces?.find(p => p.status !== CarStatusTypes[CarStatusTypes.Published]) === undefined &&
          !this.campaignDetail?.sold;
      },
      error: () => {
        this.openDialog("Error refreshing campaign data.");
      }
    });
}
