Error: src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.html:44:113 - error TS2740: Type 'AbstractControl<any, any>' is missing the following properties from type 'FormGroup<any>': controls, registerControl, addControl, removeControl, and 2 more.

44                                             <tr *ngFor="let control of customAttributes.controls; let i=index" [formGroup]="control">
                                                                                                                   ~~~~~~~~~

  src/app/campaign-modification/per-channel/marketplace-metadata/marketplace-metadata.component.ts:14:16
    14   templateUrl: './marketplace-metadata.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplaceMetadataComponent.




× Failed to compile.