            <h5 *ngIf="!campaignDetail.draft">Marketplace(s) Status <i class="bi bi-exclamation-square-fill"
                 *ngIf="!correctCampaignStatus"
                 title="Please make sure the current status is correct"></i>
              <a *ngIf="!campaignDetail.draft"
                 title="Refresh status"
                 aria-label="Refresh status"
                 class="btn btn-sm btn-outline-secondary">
                <i class="bi bi-pencil-fill"></i>
              </a>
            </h5>