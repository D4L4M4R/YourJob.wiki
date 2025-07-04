export class CampaignDetailResolved {
  campaignDetail: CampaignDetail | undefined;
  campaignModificationEntity: CampaignModificationEntity | undefined;
  masterData : Record<TabType, MasterData[]> | undefined;
  error?: any;
}