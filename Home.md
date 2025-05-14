private campaignDetailResolvedSubject = new BehaviorSubject<CampaignDetailResolved | null>(null);
campaignDetailResolved$ = this.campaignDetailResolvedSubject.asObservable();

updateCampaignDetailResolved(data: CampaignDetailResolved): void {
  this.campaignDetailResolvedSubject.next(data);
}
