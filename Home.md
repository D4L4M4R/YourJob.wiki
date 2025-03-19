Tengo en Angular los controles OptionItemComponent y OptionsComponent.
Esto es lo que contienen:

options.component.ts:

import { Component, HostListener, Input, OnDestroy, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable, Subscription, of } from 'rxjs';
import { ActivatedRoute } from '@angular/router';
import { CampaignDetailResolved } from '../../CampaignDetailResolved';
import { MapperCampaignDataService } from '../../mapper-campaign-data-service';
import { CanComponentDeactivate } from '../secondary-data.guard';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { CampaignModificationSectionBase } from '../campaign-modification-section-base';
import { DatePipe } from '@angular/common';
import { Options } from '../../campaign-modification-entity';
import { OptionDetail } from '../../campaign-detail';
import { CampaignModificationMapperService } from '../../campaign-modification-mapper.service';
import { CampaignModificationService } from '../../campaign-modification.service';
import { uniqueNameValidator } from 'src/app/shared/validators/uniquename-validator';
import { PolicyTypes } from 'src/app/core/common';
import { AuthService } from 'src/app/core/auth.service';

@Component({
  selector: 'pm-options',
  templateUrl: './options.component.html'
})
export class OptionsComponent extends CampaignModificationSectionBase implements CanComponentDeactivate, OnInit, OnDestroy {
  @Input() attributeName: string | undefined;

  constructor(dialog: MatDialog, private fb: FormBuilder, authService: AuthService, route: ActivatedRoute, undoService: MapperCampaignDataService,
    campaignModificationFormStatusService: CampaignModificationFormStatusService,
    campaignModificationService: CampaignModificationService,
    campaignModificationMapperService : CampaignModificationMapperService, datePipe: DatePipe) {
    super(dialog, campaignModificationFormStatusService, campaignModificationService,campaignModificationMapperService, route, undoService, datePipe, TabType.Metadata, authService);
    this.initForm();
  }

  protected loadInitialInformation() {
    let optionsData = this.campaignDetailResolved?.campaignModificationEntity?.options;
    if (optionsData) {
      this.parentForm.setControl('options', this.fb.array(this.buildOptionsFromList(optionsData?.options),uniqueNameValidator(['name', 'uniqueId','parentUniqueId'])));
      this.parentForm.patchValue({
        includedFeature: optionsData.includedFeature,
        specialFeatures: optionsData.specialFeatures,
        multimediaFunctionality: optionsData.multimediaFunctionality,
      });
    }
    this.checkManagementPolicy();
  }

  protected initForm() {
    this.parentForm = this.fb.group(
      {
      options: this.fb.array([this.buildOption()], uniqueNameValidator(['name', 'uniqueId','parentUniqueId'])),
        includedFeature: [null, Validators.maxLength(2000)],
        specialFeatures: [null, Validators.maxLength(2000)],
        multimediaFunctionality: [null, Validators.maxLength(2000)],
      }
    )
    this.checkManagementPolicy();
  }
  protected onSubmit() : boolean {
    if (this.parentForm?.valid) {
      const formValues = this.parentForm.value;
      let dataAux = new Options(formValues.options,formValues.multimediaFunctionality,formValues.includedFeature,formValues.specialFeatures);
      if (this.campaignDetailResolved?.campaignModificationEntity) {
        formValues.options.sort((a: { name: any; }, b: { name: any; }) => a.name!.trimStart().toLowerCase().localeCompare(b.name!.trimStart().toLowerCase()));
        if (this.campaignDetailResolved?.campaignModificationEntity?.options){
          this.campaignDetailResolved.campaignModificationEntity.options = { ...dataAux };
          this.markPristine(false);
          return true;
        }  
        else {
          console.error('No options to store');
        }      
      }
      else {
        console.error('No options to store');
      }
    }
    else {
      this.markAllAsTouched();
    }
    return false;
  }  

  private buildOptionsFromList(options: OptionDetail[] | undefined): FormGroup[] {
    let formGroups: FormGroup[] = [];
    if (options && options?.length > 0) {
      options.sort((a, b) => a.name!.trimStart().toLowerCase().localeCompare(b.name!.trimStart().toLowerCase()));

      if (options) {
        options.forEach(item => {
          let offersCreateFieldsFB = this.buildOption(item.category, item.isAffectingPrice,
            item.isStandardEquipment, item.name, item.parentUniqueId, item.uniqueId);
          formGroups.push(offersCreateFieldsFB);
        });
      };
    }
    return formGroups;
  }
  onOptionDeleted(index: number) {
    this.removeOption(index);
  }
  protected addOption(): void {
    this.parentOptions.push(this.buildOption());
    this.markDirty(true);
  }
  private removeOption(index: number): void {
    this.parentOptions.removeAt(index);
    this.markDirty(true);
  }
  get parentOptions(): FormArray {
    return this.parentForm.get('options') as FormArray;
  }
  buildOption(category: string = '', isAffectingPrice: boolean = false, isStandardEquipment: boolean = false,
    name: string = '', parentUniqueId: string = '', uniqueId: string = ''): FormGroup {

    return this.fb.group({
      category: [category, [Validators.maxLength(50)]],
      isAffectingPrice: [isAffectingPrice],
      isStandardEquipment: [isStandardEquipment],
      name: [name, [Validators.required, Validators.maxLength(300)]],
      parentUniqueId: [parentUniqueId, [Validators.maxLength(40)]],
      uniqueId: [uniqueId, [Validators.maxLength(40)]]
    });
  }

}

options.component.html:

<form [formGroup]="parentForm">
    <div class="row">
        <mat-card class="mat-mdc-card-campaign-modification">
            <mat-card-actions align="end"
                              class="mat-mdc-card-buttons">
                <div class="text-danger" *ngIf="!this.parentValid">
                    <h1><i class="bi bi-exclamation-square-fill"></i></h1>
                </div> 
                <a (click)="onUndoChanges()"
                    *ngIf="!parentForm.disabled"
                   title="Undo"
                   class="btn btn-outline-danger"><i class="bi bi-arrow-counterclockwise"></i></a>                
            </mat-card-actions>
            <mat-card-content>
                <div class="row">
                    <div class="col-md-12 col-lg-12">
                        <h5>
                            <label>Options</label>
                        </h5>
                        <div class="table-responsive">
                            <table class="table">
                                <thead>
                                    <tr>
                                        <th>
                                            Name
                                        </th>
                                        <th style="max-width: 80px;">
                                            Category
                                        </th>
                                        <th style="max-width: 80px;">
                                            Affects Price
                                        </th>
                                        <th style="max-width: 80px;">
                                            Is Standard
                                        </th>

                                        <th style="max-width: 80px;">
                                            Unique Id
                                        </th>
                                        <th style="max-width: 80px;">
                                            Parent Unique Id
                                        </th>
                                        <th *ngIf="!parentForm.disabled">
                                        </th>
                                    </tr>
                                </thead>
                                <tbody style="min-width: 900px;overflow-x: hidden;">
                                    <ng-container formArrayName="options"
                                                  *ngFor="let option of parentOptions.controls; let i=index">
                                        <tr pm-option-item
                                            [i]="i"
                                            [formGroup]="getFormGroup(option)"
                                            [disabled]="parentForm.disabled"
                                            (onOptionDeleted)="onOptionDeleted($event)"></tr>
                                    </ng-container>                                    
                                </tbody>
                            </table>
                            <div class="text-danger" *ngIf="this.parentForm.get('options')?.hasError('uniqueNameValidator')">
                                * {{ this.parentForm.get("options")?.getError("uniqueNameValidator")?.message}}
                            </div>
                        </div>
                        <div class="card-footer text-right" *ngIf="!parentForm.disabled">
                            <button class="btn btn-outline-primary"
                                    type="button"
                                    [title]="this.parentForm.get('options')?.valid ? 'Add more' : 'Disabled until the existing option data is valid'"
                                    [disabled]="!this.parentForm.get('options')?.valid"
                                    (click)="addOption()">
                                Add more
                            </button>
                        </div>
                    </div>
                    <div class="col-md-12 col-lg-12">
                        <div class="row">
                            <div class="col-6">
                                <pm-list-comma-separated-control formControlName="includedFeature"
                                                                 toolTip="List of included features"
                                                                 [isDisabled]="parentForm.disabled"
                                                                 label="Included Features"></pm-list-comma-separated-control>
                                <span id="ifHelp" *ngIf="!parentForm.disabled"
                                      class="form-text">
                                    Include a list of included features
                                </span>
                            </div>
                            <div class="col-6">
                                <pm-list-comma-separated-control formControlName="specialFeatures"
                                                                [isDisabled]="parentForm.disabled"
                                                                 toolTip="Describe features that are highly product specific, and not part of any larger value set. Comma separated list of special features"
                                                                 label="Special Features"></pm-list-comma-separated-control>
                                <span id="sfHelp" *ngIf="!parentForm.disabled"
                                      class="form-text">
                                    Include a list of special features
                                </span>
                            </div>
                            <div class="col-6">
                                <pm-list-comma-separated-control formControlName="multimediaFunctionality"
                                                                 toolTip="Multimedia system onboard"
                                                                 [isDisabled]="parentForm.disabled"
                                                                 label="Multimedia Functionality"></pm-list-comma-separated-control>
                                <span id="mfHelp" *ngIf="!parentForm.disabled"
                                      class="form-text">
                                    Include a list of multimedia functionality
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </mat-card-content>
        </mat-card>
    </div>
</form>

option-item.component.ts:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { OptionDetail} from 'src/app/campaign-modification/campaign-detail';
import {MatSlideToggleModule} from '@angular/material/slide-toggle';

@Component({
  selector: '[pm-option-item]',
  templateUrl: './option-item.component.html',
  styleUrls: ['./option-item.component.css']
})
export class OptionItemComponent implements OnInit {

  @Input() i:number = 0;
  @Input() formGroup!: FormGroup;
  @Input() disabled: boolean = false;
  @Output() onOptionDeleted = new EventEmitter();
  constructor() { }

  markAsTouched() {
    this.formGroup.markAllAsTouched();
  }
  ngOnInit(): void {
  }
  removeOption(index:number):void
  {
    this.onOptionDeleted.next(index);
  }
}


option-item.component.html:

<ng-container [formGroup]="formGroup">
    <td style="min-width: 300px;">
        <input class="form-control"
               type="text"
               formControlName="name"              
               data-val="true"
               data-val-required="Name is required"
               [ngClass]="{'is-invalid': (formGroup.get('name')?.touched || formGroup.get('name')?.dirty) && !formGroup.get('name')?.valid }">
        <span class="invalid-feedback">
            <span>* Required name with maximum 300 characters</span>
        </span>
    </td>
    <td>
        <input class="form-control"               
               type="text"
               formControlName="category"
               [ngClass]="{'is-invalid': (formGroup.get('category')?.touched || formGroup.get('category')?.dirty) && !formGroup.get('category')?.valid }">
        <span class="invalid-feedback">
            <span>* Maximum 50 characters</span>
        </span>
    </td>
    <td>
        <mat-slide-toggle formControlName="isAffectingPrice"></mat-slide-toggle>
    </td>
    <td>
        <mat-slide-toggle formControlName="isStandardEquipment"></mat-slide-toggle>
    </td>
    <td>
        <input class="form-control"
               type="text"              
               formControlName="uniqueId"
               [ngClass]="{'is-invalid': (formGroup.get('uniqueId')?.touched || formGroup.get('uniqueId')?.dirty) && !formGroup.get('uniqueId')?.valid }">
        <span class="invalid-feedback">
            <span>* Maximum 40 characters</span>
        </span>
    </td>
    <td>
        <input class="form-control"
               type="text"               
               formControlName="parentUniqueId"
               [ngClass]="{'is-invalid': (formGroup.get('parentUniqueId')?.touched || formGroup.get('parentUniqueId')?.dirty) && !formGroup.get('parentUniqueId')?.valid }">
        <span class="invalid-feedback">
            <span>* Maximum 40 characters</span>
        </span>
    </td>
    <td class="text-right" style="min-width: 80px;" *ngIf="!disabled">
        <a class="btnRemoveItem btn btn-block btn-sm btn-outline-danger"
            [ngClass]="{'disabled-link': disabled}"
           (click)="removeOption(i)">
            <i class="bi bi-dash-lg"></i>            
        </a>
    </td>
</ng-container>


option-item.component.css:

.checkbox-container{
    display:flex;
    align-items: center;
}
.checkbox-label{
    margin-left:5px;
}
.disabled-link{
    pointer-events: none;
    color: gray;
}


Esto funciona bien. El único problema es que cuando se introduce un option que está repetido, aparece el mensaje "* Value of name must be unique" abajo del todo.
Lo que necesito es modificarlo para que cuando se introduzca un name duplicado, aparezce el mensaje debajo del option y se marquen las opciones duplicadas con un ligero highlight, y cuando se corrija desaparezca el mensaje y el highlight de las opciones
