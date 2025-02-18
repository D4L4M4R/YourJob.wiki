Error: src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.html:46:49 - error NG5002: Can't have multiple template bindings on one element. Use only one attribute prefixed with *

46                                                 *ngIf="getMetadata(control.get('attribute')?.value) as metadata">
                                                   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.ts:12:16
    12   templateUrl: './marketplace-metadata.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplaceMetadataComponent.


Error: src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.html:46:68 - error TS2339: Property 'control' does not exist on type 'MarketplaceMetadataComponent'.

46                                                 *ngIf="getMetadata(control.get('attribute')?.value) as metadata">
                                                                      ~~~~~~~

  src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.ts:12:16
    12   templateUrl: './marketplace-metadata.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplaceMetadataComponent.




× Failed to compile.