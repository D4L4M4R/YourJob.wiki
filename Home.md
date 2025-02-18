Te paso el html y el código typescript:

import { ChangeDetectorRef, Component, Input, OnDestroy, OnInit } from '@angular/core';
import { ComponentBase } from 'src/app/core/componentBase';
import { CanComponentDeactivate } from '../../campaign-modification-sections/secondary-data.guard';
import { AbstractControl, FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable, of, Subscription } from 'rxjs';
import { EnumMainData, MainDataMetadata } from 'src/app/enums/enumMetadata';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';

@Component({
  selector: 'pm-marketplace-metadata',
  templateUrl: './marketplace-metadata.component.html',
  styleUrls: ['./marketplace-metadata.component.css']
})
export class MarketplaceMetadataComponent extends ComponentBase implements OnInit, OnDestroy, CanComponentDeactivate {
  @Input() initialData: Record<string, string> = {};

  metadata = MainDataMetadata;
  selectedValue: string = "";
  subConfirmDialog: Subscription | undefined;

  enumOptions = Object.values(EnumMainData).sort((a, b) => a.localeCompare(b));
  customAttributes!: FormArray;

  constructor(
    private fb: FormBuilder,
    private cdRef: ChangeDetectorRef,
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
  }

  loadInitialData(): void {
    this.initialData = {
      "Title": "Sample Title",
      "Year": "2023-06-22",
      "Currency": "USD"
    };

    Object.entries(this.initialData).forEach(([key, value]) => {
      const metadata = MainDataMetadata.getMetadata(key as EnumMainData);
      if (!metadata) return; // No añadir si el atributo no está en el enum

      const validators = [];
      if (metadata.validators.required) validators.push(Validators.required);
      if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
      if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
      if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));

      this.customAttributes.push(this.fb.group({
        attribute: [key],
        value: [value, validators]
      }));
    });
  }

  getMetadata(attribute: string): MainDataMetadata | null {
    return MainDataMetadata.getMetadata(attribute as EnumMainData);
  }

  addValueToList(): void {
    if (this.selectedValue) {
      const key = this.getEnumKeyByValue(this.selectedValue);
      if (!key) return;

      const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);

      if (exists) {
        this.openDialog(`This attribute '${this.selectedValue}' is already in the list.`);
      } else {
        console.log("Añadimos el valor");
        const metadata = this.getMetadata(this.selectedValue);
        if (!metadata) return;

        const validators = [];
        if (metadata.validators.required) validators.push(Validators.required);
        if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
        if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
        if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));

        this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: ['', validators] }));
        this.cdRef.detectChanges();

        this.selectedValue = '';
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
    const dictionary: Record<string, string> = {};
    this.customAttributes.controls.forEach(control => {
      dictionary[control.get('attribute')?.value] = control.get('value')?.value;
    });
    console.log('Sending to API:', dictionary);

    if (Object.keys(dictionary).length == 0)
      console.log("Call API DELETE method.")
    else
      console.log("Call API PUT method.")
  }

  private getEnumKeyByValue(value: string): string | undefined {
    return Object.keys(EnumMainData).find(key => EnumMainData[key as keyof typeof EnumMainData] === value);
  }

  private openConfirmDialog(message: string, textButtonAccept: string, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }
}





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
                                   [(ngModel)]="selectedValue"
                                   [matAutocomplete]="auto">
                            <mat-autocomplete #auto="matAutocomplete">
                                <mat-option *ngFor="let option of enumOptions"
                                            [value]="option"
                                            class="autocomplete-option">
                                    {{option}}
                                </mat-option>
                            </mat-autocomplete>
                        </div>
                        <div class="d-inline-block p-2">
                            <button class="btn btn-outline-primary"
                                    (click)="addValueToList()"
                                    type="button">
                                Add
                            </button>
                        </div>
                    </div>
                </div>

                <mat-card appearance="outlined"
                          *ngIf="customAttributes.length>0">
                    <mat-card-header>
                        <mat-card-subtitle>
                            <h4><i class="bi bi-list-stars"></i> Attributes modifying</h4>
                        </mat-card-subtitle>
                    </mat-card-header>
                    <mat-card-content>
                        <div class="row">
                            <div class="col-xs-12 col-sm-12 col-md-12">
                                <div class="table-responsive">
                                    <table class="table table-borderless">
                                        <tbody>
                                            <ng-container
                                                          *ngFor="let control of customAttributes.controls; let i = index">
                                                <tr *ngIf="getMetadata(control.get('attribute')?.value) as metadata"
                                                    [formGroup]="getFormGroup(control)">
                                                    <td>
                                                        <label>{{ control.get('attribute')?.value }}</label>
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

                                                        <!-- Mensajes de error -->
                                                        <div *ngIf="control.get('value')?.invalid && control.get('value')?.touched"
                                                             class="text-danger">
                                                            <small
                                                                   *ngIf="control.get('value')?.errors?.['required']">This
                                                                field is required.</small>
                                                            <small *ngIf="control.get('value')?.errors?.['min']">Minimum
                                                                value: {{ metadata.validators.min }}</small>
                                                            <small *ngIf="control.get('value')?.errors?.['max']">Maximum
                                                                value: {{ metadata.validators.max }}</small>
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


cuando llamo a addValueToList, en la línea
const metadata = MainDataMetadata.getMetadata(key);

metadata siempre es null, sin embargo en loadInitialData encuentra todos los elementos y los crea y pinta bien y con sus validaciones
