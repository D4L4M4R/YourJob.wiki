src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.html:59:185 - error TS2532: Object is possibly 'undefined'.

59                                                         <small *ngIf="control.get('value')?.errors?.['min']">Minimum value: {{ getMetadata(control.get('attribute')?.value)?.validators.min }}</small>
                                                                                                                                                                                           ~~~

  src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.ts:12:16
    12   templateUrl: './marketplace-metadata.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplaceMetadataComponent.