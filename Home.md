Ahora necesito saber por qué en mi componente:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { Observable } from 'rxjs';
import { NoteDetail } from 'src/app/campaign-modification/campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { NoteModificationService } from '../../note-modification.service';

@Component({
  selector: 'pm-notes-list',
  templateUrl: './notes-list.component.html',
  styleUrls: ['./notes-list.component.css']
})
export class NotesListComponent extends ComponentBase implements OnInit {
  @Input() disabled: boolean = false;
  @Input() notes: NoteDetail[] = [];

  @Output() onEditItem = new EventEmitter();
  @Output() onDeleteItem = new EventEmitter();

  current_index: number = -1;
  status: FormStatus = FormStatus.Read;

  constructor(dialog: MatDialog, private noteService: NoteModificationService) {
    super(dialog);
  }

  ngOnInit(): void {

  }

  editItem(index: number): void {
    if (this.status == FormStatus.Edit && this.current_index !== index) {
      this.openConfirmDialog('There is another note under edition. Discard changes and edit this note?', "Edit this note").subscribe((response) => {
        if (response) {
          this.setEditing(index);
        }
      });
    }
    else {
      if (this.status == FormStatus.New) {
        this.openConfirmDialog('You are adding a note. Discard changes and edit this note?', "Edit this note").subscribe((response) => {
          if (response) {
            this.setEditing(index);
          }
        });
      }
      else {
        this.setEditing(index);
      }
    }
  }

  deleteItem(index: number): void {
    this.openConfirmDialog('Are you sure you want to delete the note?', "Delete").subscribe((response) => {
      if (response) {
        this.onDeleteItem.emit(index);
      }
    });
  }

  private setEditing(index: number): void {
    this.onEditItem.emit(index);
  }

  private openConfirmDialog(message: string, textButtonAccept: string): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept }
    });

    return dialogRef.afterClosed();
  }
}

con html:

<div class="row">
    <ng-container *ngIf="notes && notes.length>0">
        <ng-container *ngFor='let note of notes, let i=index'>
            <div pm-note-edit
                 [index] = "i"
                 [editing]="i === current_index"
                 (onEditItem)="editItem(i)"
                 (onDeleteItem)="deleteItem(i)"
                 [disabled]="disabled"
                 [ngClass]="!disabled?'col-md-12 col-lg-6':'col-4'"></div>
        </ng-container>
    </ng-container>
    <ng-container *ngIf="!notes || notes.length==0">
        <div style="height:350px;"
             class="d-flex justify-content-center align-items-center">
            <h3 class="text-center text-danger fw-bold">
                <i class="bi bi-exclamation-triangle"></i>
                <div>No notes found.</div>
            </h3>
        </div>
    </ng-container>
</div>

Me da estos errores:

Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.html:5:18 - error NG8002: Can't bind to 'index' since it isn't a known property of 'div'.

5                  [index] = "i"
                   ~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.ts:12:16
    12   templateUrl: './notes-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesListComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.html:6:18 - error NG8002: Can't bind to 'editing' since it isn't a known property of 'div'.

6                  [editing]="i === current_index"
                   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.ts:12:16
    12   templateUrl: './notes-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesListComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.html:6:17 - error NG8001: 'pm-note-edit' is not a known element:
1. If 'pm-note-edit' is an Angular component, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      

  6                 <pm-note-edit [disabled]="disabled"
                    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  7                               [form]="form"
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
...
  9                               (onCancelEdit)="cancelEdit()"
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 10                               (onSaveItem)="saveItem($event)">
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.ts:9:16
    9   templateUrl: './notes-orchestrator.component.html',
                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesOrchestratorComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.html:6:31 - error NG8002: Can't bind to 'disabled' since it isn't a known property of 'pm-note-edit'.
1. If 'pm-note-edit' is an Angular component and it has 'disabled' input, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

6                 <pm-note-edit [disabled]="disabled"
                                ~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.ts:9:16
    9   templateUrl: './notes-orchestrator.component.html',
                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesOrchestratorComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.html:7:31 - error NG8002: Can't bind to 'form' since it isn't a known property of 'pm-note-edit'.
1. If 'pm-note-edit' is an Angular component and it has 'form' input, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

7                               [form]="form"
                                ~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.ts:9:16
    9   templateUrl: './notes-orchestrator.component.html',
                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesOrchestratorComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.html:10:54 - error TS2345: Argument of type 'Event' is not assignable to parameter of type 'NoteDetail'.
  Type 'Event' is missing the following properties from type 'NoteDetail': id, date, isPersonal, content

10                               (onSaveItem)="saveItem($event)">
                                                        ~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.ts:9:16
    9   templateUrl: './notes-orchestrator.component.html',
                     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesOrchestratorComponent.




× Failed to compile.

Cuando NoteEditComponent tiene esto:

import { Component, EventEmitter, Input, OnDestroy, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable } from 'rxjs';
import { NoteDetail, PricingDetail } from 'src/app/campaign-modification/campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';

@Component({
  selector: '[pm-note-edit]',
  templateUrl: './note-edit.component.html',
  styleUrl: './note-edit.component.css'
})
export class NoteEditComponent extends ComponentBase implements OnInit, OnDestroy {
  @Input() disabled: boolean = false;
  @Input() form!: FormGroup;

  @Output() onAddItem = new EventEmitter();
  @Output() onCancelEdit = new EventEmitter();
  @Output() onSaveItem = new EventEmitter<NoteDetail>();

  currentEditingItemId: string = "";

  status: FormStatus = FormStatus.Read;
  formStatus = FormStatus;

  constructor(dialog: MatDialog) {
    super(dialog);
  }

  ngOnInit(): void {

  }

  ngOnDestroy(): void {

  }

  onNoteAdding() {
    if (this.currentEditingItemId) {
      this.openConfirmDialog('There is a note under edition. Discard changes and add new note?', "Add new note").subscribe((response) => {
        if (response) {
          this.onAddItem.next(null);
        }
      });
    }
    else {
      this.onAddItem.next(null);
    }
  }

  private openConfirmDialog(message: string, textButtonAccept: string, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }
}

Y en el módulo están ambos componentes:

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
import { NotesOrchestratorComponent } from './notes-modification/notes-orchestrator/notes-orchestrator.component';
import { NoteEditComponent } from './notes-modification/notes-orchestrator/note-edit/note-edit.component';
import { NotesListComponent } from './notes-modification/notes-orchestrator/notes-list/notes-list.component';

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
    CustomizationMarketplacesComponent,
    NotesOrchestratorComponent,
    NoteEditComponent,
    NotesListComponent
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
                  },
                  {
                    path: 'notes',
                    component: NotesOrchestratorComponent,
                    canDeactivate: [canDeactivateGuard]
                  },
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
