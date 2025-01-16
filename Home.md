Tengo este module con estas rutas:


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
    PricingModificationComponent,
    PricingOrchestratorComponent,
    SalePriceComponent,
    ImagesModificationComponent,
    CreateImageComponent,
    ImagesListComponent,
    ImageComponent, PricingModificationPerChannelComponent, MarketplacePricingsComponent, PopupGlobalInfoPricingsComponent,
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
            component: CampaignModificationComponent,
            canDeactivate: [canDeactivateGuard],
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
            path: 'pricings',
            component: PricingModificationComponent,
            canDeactivate: [canDeactivateGuard]
          },
          {
            path: 'images',
            component: ImagesModificationComponent,
            canDeactivate: [canDeactivateGuard]
          },
          {
            path: 'pricingsperchannel',
            component: PricingModificationPerChannelComponent,
            canDeactivate: [canDeactivateGuard],
            children: [
              {
                path: ':marketplaceId',
                component: MarketplacePricingsComponent,
              },
            ]
          },
        ]
      }
    ]),
    ...
  ]
})
export class CampaignModificationModule { }


En el PricingModificationComponent tengo este enlace:

    <a class="text-left btn btn-link"
       [routerLink]="['../pricingsperchannel']">
        Set up pricing customization per channel
    </a>
	
	
Ahora mismo tal y como lo tengo, si estoy en la ruta de pricings:

http://localhost:4200/campaignModification/fe68d7f7-b783-49cb-b1e1-85ee3f3ac286/pricings

y hago click en el enlace, me lleva a aquí:

http://localhost:4200/campaignModification/fe68d7f7-b783-49cb-b1e1-85ee3f3ac286/pricingsperchannel


Cómo puedo cambiar las rutas del module y el enlace para que me lleve a aquí:

http://localhost:4200/campaignModification/fe68d7f7-b783-49cb-b1e1-85ee3f3ac286/pricings/pricingsperchannel

y me cargue correctamente el componente?