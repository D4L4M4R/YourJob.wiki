Al final mi componente ha quedado así:

<div class="row">
    <div class="col">
        <mat-card>
            <mat-card-content>
                <div class="row">
                    <div class="col">
                        <div class="d-inline-block p-2">
                            <label>Search for an attribute to customize its value</label>
                            <input type="text"
                                   class="form-control autocomplete-input"
                                   matInput
                                   [formControl]="searchControl"
                                   [matAutocomplete]="auto">
                            <mat-autocomplete #auto="matAutocomplete">
                                <mat-option *ngFor="let option of filteredOptions"
                                            [value]="option"
                                            class="autocomplete-option">
                                    {{option}}
                                </mat-option>
                            </mat-autocomplete>
                        </div>
                        <div class="d-inline-block p-2">
                            <button class="btn btn-toolbar text-primary"
                                    (click)="addValueToList()"
                                    type="button">
                                <i class="bi bi-plus-circle"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <mat-card appearance="outlined"
                          *ngIf="customAttributes.length>0">
                    <mat-card-header>
                        <mat-card-subtitle>
                            <h4><i class="bi bi-list-stars"></i> Attributes modifying
                                ({{customAttributes.controls.length}})</h4>
                        </mat-card-subtitle>
                    </mat-card-header>
                    <mat-card-content>
                        <div class="row">
                            <div class="col-xs-12 col-sm-12 col-md-12 content-metadata-attributes-list">
                                <div class="table-responsive">
                                    <table class="table table-borderless">
                                        <tbody>
                                            <ng-container
                                                          *ngFor="let control of customAttributes.controls; let i = index">
                                                <tr *ngIf="getMetadata(control.get('attribute')?.value) as metadata"
                                                    [formGroup]="getFormGroup(control)">
                                                    <td class="col-1">
                                                        <label>
                                                            {{ control.get('attribute')?.value }}
                                                        </label>
                                                        <label *ngIf="metadata.validators?.required">*</label>
                                                    </td>
                                                    <td>
                                                        <ng-container [ngSwitch]="metadata.type">
                                                            <input *ngSwitchCase="'text'"
                                                                   type="text"
                                                                   class="form-control"
                                                                   formControlName="value">
                                                            <input *ngSwitchCase="'number'"
                                                                   type="number"
                                                                   class="form-control"
                                                                   formControlName="value">
                                                            <input *ngSwitchCase="'date'"
                                                                   type="date"
                                                                   class="form-control"
                                                                   formControlName="value">
                                                            <textarea *ngSwitchCase="'textarea'"
                                                                      class="form-control"
                                                                      formControlName="value"></textarea>
                                                            <input *ngSwitchDefault
                                                                   type="text"
                                                                   class="form-control"
                                                                   formControlName="value">
                                                        </ng-container>

                                                        <div *ngIf="control.get('value')?.invalid && control.get('value')?.touched"
                                                             class="text-danger">
                                                            <small
                                                                   *ngIf="control.get('value')?.errors?.['required']">This
                                                                field is required.</small>
                                                            <small *ngIf="control.get('value')?.errors?.['min']">Minimum
                                                                value: {{ metadata.validators.min }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['max']">Maximum
                                                                value: {{ metadata.validators.max }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['minlength']">Minimum
                                                                Length: {{ metadata.validators.minLength }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['maxlength']">Maximum
                                                                Length: {{ metadata.validators.maxLength }}</small>
                                                            <small
                                                                   *ngIf="control.get('value')?.errors?.['pattern']">Invalid
                                                                format.</small>
                                                        </div>
                                                    </td>
                                                    <td>
                                                        <button type="button"
                                                                class="btn btn-toolbar text-danger"
                                                                (click)="removeAttribute(i)">
                                                            <span class="bi bi-x-square"></span>
                                                        </button>
                                                    </td>
                                                </tr>
                                            </ng-container>
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        </div>
                    </mat-card-content>
                </mat-card>
            </mat-card-content>
        </mat-card>
    </div>
</div>

<div class="p-2">
    <button class="btn btn-primary"
            type="button"
            (click)="sendToApi()">
        Send
    </button>
</div>


import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import { ComponentBase } from 'src/app/core/componentBase';
import { CanComponentDeactivate } from '../../campaign-modification-sections/secondary-data.guard';
import { AbstractControl, FormArray, FormBuilder, FormControl, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { combineLatestWith, Observable, of, Subscription } from 'rxjs';
import { EnumMetadata, MainDataMetadata } from 'src/app/enums/enumMetadata';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { ActivatedRoute, Data } from '@angular/router';
import { CampaignDetailResolved } from '../../CampaignDetailResolved';
import { CampaignDetail, CustomAttributeDetail } from '../../campaign-detail';

@Component({
  selector: 'pm-marketplace-metadata',
  templateUrl: './marketplace-metadata.component.html',
  styleUrls: ['./marketplace-metadata.component.css']
})
export class MarketplaceMetadataComponent extends ComponentBase implements OnInit, OnDestroy, CanComponentDeactivate {

  //marketplaceId: string | undefined;
  campaignDetail!: CampaignDetail;
  campaignDetailResolved: CampaignDetailResolved | undefined;

  metadata = MainDataMetadata;
  subConfirmDialog: Subscription | undefined;
  subSearchControl: Subscription | undefined;

  initialData: CustomAttributeDetail[] | undefined;

  enumOptions!: EnumMetadata[];
  customAttributes!: FormArray;

  filteredOptions: string[] = [];
  searchControl = new FormControl('');

  constructor(
    private fb: FormBuilder,
    private route: ActivatedRoute,
    dialog: MatDialog
  ) {
    super(dialog);
    this.customAttributes = this.fb.array([]);
  }

  ngOnInit(): void {
    this.loadInitialData();
  }

  ngOnDestroy(): void {
    if (this.subConfirmDialog)
      this.subConfirmDialog.unsubscribe();

    if (this.subSearchControl)
      this.subSearchControl.unsubscribe();
  }

  loadInitialData(): void {
    this.enumOptions = Object.values(EnumMetadata).sort((a, b) => a.localeCompare(b));
    this.filteredOptions = [...this.enumOptions];

    this.subSearchControl = this.searchControl.valueChanges.subscribe(value => {
      if (value)
        this.filterOptions(value);
    });

    let data = this.route.parent?.parent?.parent?.data ?? of([]);
    this.route.paramMap.pipe(combineLatestWith(data))
      .subscribe(([params, parentData]) => {
        const marketplaceIdParam = params.get('marketplaceId');
        this.campaignDetailResolved = (parentData as Data)['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved) {
          if (this.campaignDetailResolved.error) {
            this.openDialog(this.campaignDetailResolved.error);
          }
          else {
            if (this.campaignDetailResolved && this.campaignDetailResolved.campaignDetail) {
              this.campaignDetail = this.campaignDetailResolved.campaignDetail;

              if (this.campaignDetail && marketplaceIdParam) {
                const marketplaceDetail = this.campaignDetail.campaignMarketplaces?.find(detail =>
                  detail.marketplaceId == marketplaceIdParam
                );

                if (marketplaceDetail) {
                  this.initialData = marketplaceDetail.metadata;

                  if (this.initialData) {
                    Object.entries(this.initialData).forEach(([pos, attribute]) => {
                      this.addElementToEditList(attribute.key as string, attribute.value);
                    });
                  }
                }
              }
            }
          }
        }
        //Do it after setting the global campaign info
        // if (marketplaceIdParam) {
        //   this.marketplaceId = marketplaceIdParam;
        // }
      });
  }

  addValueToList(): void {
    const selectedValue = this.searchControl.value;

    if (selectedValue) {
      const key = this.getEnumKeyByValue(selectedValue) as EnumMetadata;
      if (!key) return;

      const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value.toLowerCase() === selectedValue.toLowerCase());

      if (exists) {
        this.openDialog(`This attribute '${selectedValue}' is already in the list.`);
      } else {
        this.addElementToEditList(selectedValue, '');
        this.searchControl.setValue('');
        this.filteredOptions = [];
      }
    }
  }

  removeAttribute(index: number): void {
    this.subConfirmDialog = this.openConfirmDialog('Are you sure you want to remove the item?', "Remove item").subscribe((response) => {
      if (response) {
        this.customAttributes.removeAt(index);
      }
    });
  }

  getMetadata(attribute: string): MainDataMetadata | null {
    return MainDataMetadata.getMetadata(attribute as EnumMetadata);
  }

  getFormGroup(control: AbstractControl): FormGroup {
    return control as FormGroup;
  }

  canDeactivate(): Observable<boolean> {
    // if (this.mainForm.dirty && !this.mainForm.disabled) {
    //   return this.openGenericConfirmDialog('Some changes are detected, if you leave you will lose them. ¿Do you want to continue?', null, false);
    // }
    return of(true);
  }

  sendToApi(): void {
    this.customAttributes.markAllAsTouched();

    this.customAttributes.controls.forEach((control, index) => {
      const attributeName = control.get('attribute')?.value;
      const valueControl = control.get('value');

      if (valueControl?.errors) {
        console.log(`Errors in attribute '${attributeName}' (Index ${index}):`, valueControl.errors);
      }
    });

    if (this.customAttributes.invalid) return;

    let dataToSend: CustomAttributeDetail[] = [];
    if (this.customAttributes.controls) {
      this.customAttributes.controls.forEach(control => {
        dataToSend?.push({
          key: control.get('attribute')?.value,
          value: control.get('value')?.value
        });
      });
    }

    console.log('Sending to API:', dataToSend);

    if (this.customAttributes.controls.length == 0)
      console.log("Call API DELETE method.")
    else
      console.log("Call API PUT method.")
  }

  private addElementToEditList(key: string, value: string | undefined): void {
    const metadata = MainDataMetadata.getMetadata(key as EnumMetadata);
    if (!metadata) return;

    const validators = [];
    if (metadata.validators.required) validators.push(Validators.required);
    if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
    if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
    if (metadata.validators.minLength !== undefined) validators.push(Validators.minLength(metadata.validators.minLength));
    if (metadata.validators.maxLength !== undefined) validators.push(Validators.maxLength(metadata.validators.maxLength));
    if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));

    Validators.maxLength

    const enumValue = (EnumMetadata as any)[key.toString()];

    this.customAttributes.push(this.fb.group({
      attribute: [enumValue],
      value: [value, validators]
    }));
  }

  private filterOptions(value: string): void {
    this.filteredOptions = value
      ? this.enumOptions.filter(option => option.toLowerCase().includes(value.toLowerCase()))
      : [...this.enumOptions];
  }

  private getEnumKeyByValue(value: string): string | undefined {
    return Object.keys(EnumMetadata).find(key => EnumMetadata[key as keyof typeof EnumMetadata] === value);
  }

  private openConfirmDialog(message: string, textButtonAccept: string, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }
}

Y este es el fichero enumMetadata.ts

export enum EnumMetadata {
    Title = "Title",
    Description = "Description",
    //Vehicle_Year = "Year",
    //Vehicle_NumberOfDoors = "NumberOfDoors",
}

export class MainDataMetadata {
    constructor(
        public description: string,
        public type: 'string' | 'number' | 'date' | 'textarea',
        public validators: { 
            required?: boolean; 
            min?: number; 
            max?: number; 
            minLength?: number; 
            maxLength?: number; 
            pattern?: RegExp 
        } = { required: true }
    ) { }

    public static Title: MainDataMetadata = new MainDataMetadata("Title", "string", { maxLength: 200 });
    public static Description: MainDataMetadata = new MainDataMetadata("Description", "textarea", { maxLength: 2000 });
    public static Vehicle_Year: MainDataMetadata = new MainDataMetadata("Year", "date");
    public static Vehicle_NumberOfDoors: MainDataMetadata = new MainDataMetadata("Number of Doors", "number", { min: 2, max: 5 });

    public static getMetadata(field: string): MainDataMetadata | null {
        const keyFromEnum = Object.entries(EnumMetadata).find(
            ([enumKey, enumValue]) => enumValue.toLowerCase() === field.toLowerCase() || enumKey.toLowerCase() === field.toLowerCase()
        )?.[0];

        if (!keyFromEnum) return null;

        return (this as any)[keyFromEnum] || null;
    }
}

Me ayudas a escribir varios tests para probar taanto los métodos como la interfaz gráfica?