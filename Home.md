fetchData(
    campaignId: string,
    draft: boolean
  ): Observable<{
    campaign: CampaignDetail;
    masterData: Record<TabType, MasterData[]>;
  }> {