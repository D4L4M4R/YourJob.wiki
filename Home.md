Este es mi componente:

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
import { PageIdentifier } from 'src/app/enums/enumPagesIdentifiers';
import { BreadcrumbComponent } from 'src/app/shared/breadcrumb/breadcrumb.component';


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

  refresh(): void {
    console.log("Refreshing");
  }

  onPatchDraft(): void {
    this.sub2 = this.campaignService.patchCampaignDraft(this.campaignDetail?.id!).subscribe(
      {
        next: () => {
          this.campaignDetail!.draft = false;
          this.openDialog("Draft published").afterClosed().subscribe(() => {
            this.breadcrumbService.onGoBack();
          });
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



Este es el módulo:

import { NgModule } from '@angular/core';
import { RouterModule } from '@angular/router';
import { CampaignModificationComponent } from './campaign-modification.component';
import { SharedModule } from '../shared/shared.module';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { CampaignModificationResolver } from './campaign-modification-resolver.service';
import { MainDataComponent } from './campaign-modification-sections/main-data/main-data.component';
import { CustomAttributesComponent } from './campaign-modification-sections/custom-attributes/custom-attributes.component';
import { MaintenanceInformationComponent } from './campaign-modification-sections/maintenance-information/maintenance-information.component';
import { OptionsComponent } from './campaign-modification-sections/options/options.component';
import { SecondaryDataComponent } from './campaign-modification-sections/secondary-data/secondary-data.component';
import { CommonModule } from '@angular/common';
import { MatTabsModule } from '@angular/material/tabs';
import { MatDialogModule } from '@angular/material/dialog';
import { OptionItemComponent } from './campaign-modification-sections/options/option-item.component';
import { UnitOfMeasureComponent } from './controls/unit-of-measure/unit-of-measure.component';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatListModule } from '@angular/material/list';
import { MatIconModule } from '@angular/material/icon';
import { MatCardModule } from '@angular/material/card';
import { MatToolbarModule } from '@angular/material/toolbar';
import { ListCommaSeparatedControlComponent } from './controls/list-comma-separated-control/list-comma-separated-control.component';
import { MatInputModule } from '@angular/material/input';
import { MatNativeDateModule } from '@angular/material/core';
import { MatChipsModule } from '@angular/material/chips';
import { TextWithMasterComponentComponent } from './controls/text-with-master-component/text-with-master-component.component';
import { MaintenanceInfoItemComponent } from './campaign-modification-sections/maintenance-information/controls/maintenance-info-item/maintenance-info-item.component';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { CustomAttributesItemComponent } from './campaign-modification-sections/custom-attributes/custom-attributes-item/custom-attributes-item.component';
import { PricingListComponent } from './pricing-modification/pricing-orchestrator/pricing-list/pricing-list.component';
import { SuggestedListComponent } from './controls/suggested-list/suggested-list.component';
import { MatSelectModule } from '@angular/material/select';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { CustomizationTabComponent } from './customization-tab.component';
import { BulletpointsComponent } from './controls/bulletpoints/bulletpoints.component';
import { BulletpointComponent } from './controls/bulletpoints/bulletpoint/bulletpoint.component';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { CreateBulletpointComponent } from './controls/bulletpoints/create-bulletpoint/create-bulletpoint.component';
import { DateControlComponent } from './controls/date-control/date-control.component';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatFormFieldModule } from '@angular/material/form-field';
import { FullModificationComponent } from './full-modification/full-modification.component';
import { ImagesModificationComponent } from '../images-modification/images-modification.component';
import { CreateImageComponent } from '../images-modification/images/create-image/create-image.component';
import { ImageComponent } from '../images-modification/images/image/image.component';
import { ImagesListComponent } from '../images-modification/images/images.component';
import { canDeactivateGuard } from './campaign-modification-sections/secondary-data.guard';
import { PricingEditComponent } from './pricing-modification/pricing-orchestrator/pricing-edit/pricing-edit.component';
import { PricingListItemComponent } from './pricing-modification/pricing-orchestrator/pricing-list/pricing-item/pricing-list-item.component';
import { SalePriceComponent } from './pricing-modification/sale-price/sale-price.component';
import { PricingOrchestratorComponent } from './pricing-modification/pricing-orchestrator/pricing-orchestrator.component';
import { MarketplacePricingsComponent } from './pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component';
import { PopupGlobalInfoPricingsComponent } from './pricing-modification/per-channel/popup-global-info/popup-global-info-pricings.component';
import { MatRadioModule } from '@angular/material/radio';
import { PricingGlobalDataComponent } from './pricing-modification/pricing-global-data/pricing-global-data.component';
import { ImagesGlobalDataComponent } from '../images-modification/images-global-data/images-global-data.component';
import { MarketplaceImagesComponent } from '../images-modification/per-channel/marketplace-images/marketplace-images.component';
import { PopupGlobalInfoImagesComponent } from '../images-modification/per-channel/popup-global-info/popup-global-info-images.component';
import { MarketplaceMetadataComponent } from './per-channel/marketplace-metadata/marketplace-metadata.component';
import { CustomizationSameDifferentComponent } from './controls/customization-same-different/customization-same-different.component';
import { CustomizationMarketplacesComponent } from './controls/customization-marketplaces/customization-marketplaces.component';
import { PopupGlobalInfoMetadataComponent } from './per-channel/marketplace-metadata/popup-global-info/popup-global-info-metadata.component';
import { MetadataDetailComponent } from './per-channel/marketplace-metadata/metadata-detail/metadata-detail.component';

@NgModule({
  declarations: [
    MainDataComponent,
    CustomAttributesComponent,
    MaintenanceInformationComponent,
    OptionsComponent,
    SecondaryDataComponent,
    CampaignModificationComponent,
    OptionItemComponent,
    CustomAttributesItemComponent,
    UnitOfMeasureComponent,
    SuggestedListComponent,
    ListCommaSeparatedControlComponent,
    TextWithMasterComponentComponent,
    MaintenanceInfoItemComponent,
    BulletpointsComponent,
    BulletpointComponent,
    CreateBulletpointComponent,
    DateControlComponent, FullModificationComponent,
    PricingListComponent,
    PricingListItemComponent,
    PricingEditComponent,
    PricingOrchestratorComponent,
    SalePriceComponent,
    ImagesModificationComponent,
    CreateImageComponent,
    ImagesListComponent,
    ImageComponent, 
    MarketplaceMetadataComponent,
    MarketplacePricingsComponent, 
    PopupGlobalInfoPricingsComponent, 
    PricingGlobalDataComponent,
    MarketplaceImagesComponent, 
    PopupGlobalInfoImagesComponent, 
    PopupGlobalInfoMetadataComponent,
    MetadataDetailComponent,
    ImagesGlobalDataComponent,
    CustomizationTabComponent,
    CustomizationSameDifferentComponent,
    CustomizationMarketplacesComponent
  ],
  imports: [
    CommonModule,
    RouterModule.forChild([
      {
        path: ':id',
        component: FullModificationComponent,
        resolve: { resolvedData: CampaignModificationResolver },
        children: [
          {
            path: '',
            redirectTo: 'metadata',
            pathMatch: 'full'
          },
          {
            path: 'metadata',
            component: CustomizationTabComponent,
            canDeactivate: [canDeactivateGuard],
            children: [
              {
                path: '',
                redirectTo: 'globaldata',
                pathMatch: 'full'
              },
              {
                path: 'globaldata',
                canDeactivate: [canDeactivateGuard],
                component: CampaignModificationComponent,
                children: [
                  {
                    path: '',
                    redirectTo: 'main',
                    pathMatch: 'full'
                  },
                  {
                    path: 'main',
                    component: MainDataComponent,
                    canDeactivate: [canDeactivateGuard]
                  },
                  {
                    path: 'secondary',
                    component: SecondaryDataComponent,
                    canDeactivate: [canDeactivateGuard]
                  },
                  {
                    path: 'options',
                    component: OptionsComponent,
                    canDeactivate: [canDeactivateGuard]
                  },
                  {
                    path: 'maintenance',
                    component: MaintenanceInformationComponent,
                    canDeactivate: [canDeactivateGuard]
                  },
                  {
                    path: 'custom',
                    component: CustomAttributesComponent,
                    canDeactivate: [canDeactivateGuard]
                  }
                ]
              },
              {
                path: 'perchannel',
                component: CustomizationMarketplacesComponent,
                children: [
                  {
                    path: ':marketplaceId',
                    canDeactivate: [canDeactivateGuard],
                    component: MarketplaceMetadataComponent,
                  },
                ]
              },
            ]            
          },
          {
            path: 'pricings',
            component: CustomizationTabComponent,
            children: [
              {
                path: '',
                redirectTo: 'globaldata',
                pathMatch: 'full'
              },
              {
                path: 'globaldata',
                canDeactivate: [canDeactivateGuard],
                component: PricingGlobalDataComponent,
              },
              {
                path: 'perchannel',
                component: CustomizationMarketplacesComponent,
                children: [
                  {
                    path: ':marketplaceId',
                    canDeactivate: [canDeactivateGuard],
                    component: MarketplacePricingsComponent,
                  },
                ]
              },
            ]
          },
          {
            path: 'images',
            component: CustomizationTabComponent,
            children: [
              {
                path: '',
                redirectTo: 'globaldata',
                pathMatch: 'full'
              },
              {
                path: 'globaldata',
                canDeactivate: [canDeactivateGuard],
                component: ImagesGlobalDataComponent,
              },
              {
                path: 'perchannel',
                component: CustomizationMarketplacesComponent,
                children: [
                  {
                    path: ':marketplaceId',
                    canDeactivate: [canDeactivateGuard],
                    component: MarketplaceImagesComponent,
                  },
                ]
              },
            ]
          },

        ]
      }
    ]),    
    SharedModule,
    FormsModule,
    ReactiveFormsModule,
    MatTabsModule,
    MatDialogModule,
    MatExpansionModule,
    MatTooltipModule,
    MatInputModule,
    MatListModule,
    MatIconModule,
    MatChipsModule,
    MatCardModule,
    MatSlideToggleModule,
    MatSelectModule,
    MatAutocompleteModule,
    MatCheckboxModule,
    MatRadioModule,
    MatDatepickerModule, MatInputModule, MatFormFieldModule, MatNativeDateModule, MatToolbarModule

  ]
})
export class CampaignModificationModule { }


Este es el Resolver:

import { map, Observable, of, Subscription, tap } from "rxjs";
import { Injectable } from "@angular/core";
import { CampaignModificationService } from "./campaign-modification.service";
import { ActivatedRouteSnapshot, Router } from "@angular/router";
import { catchError } from "rxjs";
import { CampaignDetail, CarDetail, ImageDetail } from "./campaign-detail";
import { CampaignDetailResolved } from "./CampaignDetailResolved";
import { CampaignModificationEntity, SecondaryInfo } from "./campaign-modification-entity";
import { MapperCampaignDataService } from "./mapper-campaign-data-service";
import { CampaignModificationMapperService } from "./campaign-modification-mapper.service";

@Injectable({
    providedIn: 'root'
})

export class CampaignModificationResolver {
    queryParamsSub: Subscription | undefined;
    searchSub: Subscription | undefined;

    constructor(private campaignModificationService: CampaignModificationService,
        private campaignModificationMapperService:CampaignModificationMapperService)
    { }

    resolve(route: ActivatedRouteSnapshot): Observable<CampaignDetailResolved> {
        let isDraft = route.parent?.url.some(segment => segment.path === 'drafts') ?? false;
        const id = route.paramMap.get('id');
        if (id != undefined) {
            let data = this.campaignModificationService.fetchData(id,isDraft)
                .pipe(
                    map((response) =>
                    (
                        {
                            campaignDetail: response.campaign,
                            masterData: response.masterData,
                            campaignModificationEntity: this.mapToCampaignModificationEntity(response.campaign),
                            error: ""
                        }
                    )),
                    catchError(err => {
                        return of(<CampaignDetailResolved>{ campaignDetail: undefined, error: err.friendlyMessage })
                    }))

            return data as Observable<CampaignDetailResolved>;
        }
        else {
            return of(<CampaignDetailResolved>{ campaignDetail: undefined, error: 'No campaign with the id ' + id });
        }
    }    
    mapToCampaignModificationEntity(response: any): CampaignModificationEntity {
        let campaignDetailLocal = response as CampaignDetail;
        return this.campaignModificationMapperService.mapCampaignDetailToCampaignModificationEntity(campaignDetailLocal);
    }
}

Esto es lo que me piden:

-Timer to ask the API for the new status every 2 minutes -> only update the marketplace statuses in the entity
-When we send changes, ask for the actual status not use the memory one to make sure the operation can be performed
-Include a button to explicitly update the status
-Use the existing endpoint to get the current marketplaces
https://api.staging.aldautomotive.com/uat/omega/dispatcherapi/Campaigns/8f303f70-3fc5-42f9-b822-689c26c8dc26/Marketplaces
Same action with 3 options


Ya he añadido el botón refresh:

          <div class="col-6">
            <h5 *ngIf="!campaignDetail.draft">Marketplace(s) Status <i class="bi bi-exclamation-square-fill"
                 *ngIf="!correctCampaignStatus"
                 title="Please make sure the current status is correct"></i>
              <a *ngIf="!campaignDetail.draft"
                 (click)="refresh()"
                 title="Refresh status"
                 aria-label="Refresh status"
                 class="btn btn-sm btn-outline-secondary ms-2 py-0 px-2 align-middle d-inline-flex align-items-center"
                 style="font-size: 0.75rem;">
                <i class="bi bi-arrow-clockwise me-1">Refresh</i>
              </a>
            </h5>
			
Me ayudas a implementar lo que me piden de manera ordenada y escalonada? (Primero el botón)