<h5 *ngIf="!campaignDetail.draft">
  Marketplace(s) Status
  <i class="bi bi-exclamation-square-fill"
     *ngIf="!correctCampaignStatus"
     title="Please make sure the current status is correct"></i>

  <a *ngIf="!campaignDetail.draft"
     title="Refresh status"
     aria-label="Refresh status"
     class="btn btn-sm btn-outline-secondary ms-2 py-0 px-2 align-middle d-inline-flex align-items-center"
     style="font-size: 0.75rem;">
    <i class="bi bi-arrow-clockwise me-1"></i> Refresh
  </a>
</h5>
