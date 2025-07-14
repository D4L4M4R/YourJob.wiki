import { PaginationInfoAPIHeader } from "src/app/core/common";

export class StockReport {
  Id: string | undefined;
  GroupSKU: string | undefined;
  CampaignSKU: string | undefined;
  OmegaId: string | undefined;
  CampaignName: string | undefined;
  CampaignStatus: string | undefined;
  CampaignStock: number | undefined;
}

export class PaginatedStockReport {
  results: StockReport[] = [];
  paginatedInfo: PaginationInfoAPIHeader | undefined;
}

export class StockReportCriteria {
  ownerId: string | undefined;
  page: number | undefined;
  pageSize: number | undefined;

}