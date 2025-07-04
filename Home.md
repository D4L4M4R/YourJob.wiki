export class CampaignDetailResolved {
  campaignDetail: CampaignDetail | undefined;
  campaignModificationEntity: CampaignModificationEntity | undefined;
  masterData : Record<TabType, MasterData[]> | undefined;
  error?: any;
}

export class MasterData {
    field: string | undefined;
    code: string | undefined;
    tenant: string | undefined;
    value: string | undefined;
    id: string | undefined;
}