src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.html:62:153 - warning NG8107: The left side of this optional chain operation does not include 'null' or 'undefined' in its type, therefore the '?.' operator can be replaced with the '.' operator.

62                                                             <small *ngIf="control.get('value')?.errors?.['max']">Maximum value: {{ metadata.validators?.max }}</small>
                                                                                                                                                           ~~~

  src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.ts:12:16
    12   templateUrl: './marketplace-metadata.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplaceMetadataComponent.