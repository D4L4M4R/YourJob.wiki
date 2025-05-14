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
