import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { Params, ActivatedRoute } from '@angular/router';
import { AuthService } from 'src/app/core/auth.service';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';
import { ComponentBase } from 'src/app/core/componentBase';
import { CampaignDetail, CarDetail, I18NitemDetail, ImageDetail } from '../campaign-detail';
import { CampaignDetailResolved } from '../CampaignDetailResolved';
import { Subscription } from 'rxjs';
import { PolicyTypes } from 'src/app/core/common';
import { ConfirmDialogComponent } from 'src/app/shared/confirm-dialog/confirm-dialog.component';
import { BreadcrumbService } from 'src/app/shared/breadcrumb/breadcrumbService';
import { CarStatusTypes } from 'src/app/enums/enumCarStatusTypes';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { CampaignSearcherService } from 'src/app/campaignsSearcher/campaignsearcher.service';


@Component({
  selector: 'pm-full-modification',
  templateUrl: './full-modification.component.html',
  styleUrls: ['./full-modification.component.css']
})
export class FullModificationComponent extends ComponentBase implements OnInit, OnDestroy {
  queryParams!: Params;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  campaignDetail: CampaignDetail | undefined;
  globalData: CampaignDetailResolved | undefined;
  carData: CarDetail | undefined;
  images: ImageDetail[] = [];
  carI18: I18NitemDetail | undefined;
  correctCampaignStatus: boolean = false;
  policyTypesEnum = PolicyTypes;
  tabType = TabType;
  wait: boolean = true;

  constructor(
    private route: ActivatedRoute,
    private authService: AuthService,
    dialog: MatDialog,
    private breadcrumbService: BreadcrumbService,
    private campaignService: CampaignSearcherService,
    private campaignModificationFormStatusService: CampaignModificationFormStatusService
  ) {
    super(dialog);
  }
  ngOnInit(): void {
    this.sub = this.route.data.subscribe(data => {
      this.globalData = data['resolvedData'] as CampaignDetailResolved;
      if (!this.globalData) {
        this.openDialog('Error retrieving info');
      } else {
        if (this.globalData.error) {
          this.openDialog(this.globalData.error);
        }
        else {
          this.campaignDetail = this.globalData.campaignDetail;

          console.log(this.globalData);

          //If created some published and no sold
          this.correctCampaignStatus = this.campaignDetail?.campaignStatus === CarStatusTypes[CarStatusTypes.Published]
            && this.campaignDetail.campaignMarketplaces?.find(p => p.status !== CarStatusTypes[CarStatusTypes.Published]) === undefined
            && !this.campaignDetail?.sold;

          if (this.campaignDetail && this.campaignDetail.i18NItems) {
            this.carI18 = this.campaignDetail?.i18NItems[0];
            this.carData = this.carI18.car;
            if (this.carData?.images && this.carData.images.length > 0) {
              this.images = [...this.carData?.images];
            }
            if (this.carData?.otherImages && this.carData.otherImages.length) {
              this.images = [...this.images, ...this.carData?.otherImages];
            }
          }
        }
      }
    });
  }
  authorize(policy: PolicyTypes): boolean {
    return this.authService.authorize(policy);
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
  }

  onPatchDraft(): void {
    this.sub2 = this.campaignService.patchCampaignDraft(this.campaignDetail?.id!).subscribe(
      {
        next: () => {
          this.campaignDetail!.draft = false;
          this.openDialog("Draft published");
        },
        error: (error: EntityTrackerError) => {
          let parsedError = this.parseModelStateErrors(error?.friendlyMessage ?? (error?.message ?? 'Some error'));
          this.openDialog(parsedError)
        }
      }
    );
  }

  onCallAPI() {
    console.log(this.campaignDetail?.campaignStatus);

    let warning: string = "";
    if (!this.correctCampaignStatus && !this.campaignDetail?.draft) {
      warning = "WARNING: The campaign has no the correct status";
    }

    if (this.campaignDetail?.campaignStatus === CarStatusTypes[CarStatusTypes.PublishingError])
      warning = "WARNING: The campaign is in publishingError, the full data will be sent";

    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      width: '400px',
      data: { title: 'Confirm', message: "Are you sure to send the changes to the API?", warning: warning }
    });
    var sub2 = dialogRef.afterClosed().subscribe(result => {
      if (result) {
        this.campaignModificationFormStatusService.sendAPI();
      }
    });
  }
  onBack(): void {
    this.breadcrumbService.onGoBack();
  }
  get hasModificationPermission(): boolean {
    return this.authService.hasModificationPermission();
  }
}
