this.campaignService.fetchData(this.campaignDetail.id, isDraft).pipe(
  map((response) => this.mapper.mapCampaignDetailToResolved(response))
).subscribe({
  next: (resolvedData) => {
    this.globalData = resolvedData;
    this.campaignDetail = resolvedData.campaignDetail;

    this.correctCampaignStatus = ...;

    // ✅ Notifica a todos los hijos
    this.campaignModificationFormStatusService.updateCampaignDetailResolved(resolvedData);
  },
  ...
});
