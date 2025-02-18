Tengo un control en Angular así:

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

                <form [formGroup]="parentForm">
                    <mat-card appearance="outlined">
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
                                            <tbody style="min-width: 900px;overflow-x: hidden;">
                                                <!-- <ng-container formArrayName="customAttributes"
                                                              *ngFor="let ca of parentCA.controls; let i=index">
                                                    <tr pm-ca-item
                                                        [i]="i"
                                                        [formGroup]="getFormGroup(ca)"
                                                        [disabled]="parentForm.disabled"
                                                        [customAttributesKeys]="customAttributesKeys$"
                                                        (onCADeleted)="onCADeleted(i)"></tr>
                                                </ng-container> -->
                                                <tr>
                                                    <td>
                                                        <label>Nombre del atributo 1</label>
                                                        <input type="text"
                                                               class="form-control" />
                                                    </td>
                                                    <td class="align-bottom">
                                                        <button type="button"
                                                                id="btnRemove"
                                                                class="btn btn-toolbar text-danger">
                                                            <span class="bi bi-x-square"></span>
                                                        </button>
                                                    </td>
                                                </tr>
                                                <tr>
                                                    <td>
                                                        <label>Nombre del atributo 2</label>
                                                        <input type="text"
                                                               class="form-control" />
                                                    </td>
                                                    <td class="align-bottom">
                                                        <button type="button"
                                                                id="btnRemove"
                                                                class="btn btn-toolbar text-danger">
                                                            <span class="bi bi-x-square"></span>
                                                        </button>
                                                    </td>
                                                </tr>
                                                <tr>
                                                    <td>
                                                        <label>Nombre del atributo 3</label>
                                                        <input type="text"
                                                               class="form-control" />
                                                    </td>
                                                    <td class="align-bottom">
                                                        <button type="button"
                                                                id="btnRemove"
                                                                class="btn btn-toolbar text-danger">
                                                            <span class="bi bi-x-square"></span>
                                                        </button>
                                                    </td>
                                                </tr>
                                            </tbody>
                                        </table>
                                    </div>
                                </div>
                            </div>
                        </mat-card-content>
                    </mat-card>
                </form>
            </mat-card-content>
        </mat-card>
    </div>
</div>

Con este código:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ComponentBase } from 'src/app/core/componentBase';
import { CanComponentDeactivate } from '../../campaign-modification-sections/secondary-data.guard';
import { FormBuilder, FormGroup } from '@angular/forms';
import { AuthService } from 'src/app/core/auth.service';
import { PopupService } from '../../pricing-modification/per-channel/popup-global-info/popup-service.service';
import { ActivatedRoute } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { Observable, of } from 'rxjs';
import { EnumMainData, MainDataMetadata } from 'src/app/enums/enumMetadata';

@Component({
  selector: 'pm-marketplace-metadata',
  templateUrl: './marketplace-metadata.component.html',
  styleUrls: ['./marketplace-metadata.component.css']
})
export class MarketplaceMetadataComponent extends ComponentBase implements OnInit, OnDestroy, CanComponentDeactivate {

  parentForm!: FormGroup;
  enumOptions = Object.values(EnumMainData).sort((a, b) => a.localeCompare(b));
  metadata = MainDataMetadata;
  selectedValue: string = "";

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private popupService: PopupService,
    //private campaignModificationService: CampaignModificationService,
    private route: ActivatedRoute,
    //private marketPricingsService: MarketPricingsService,
    dialog: MatDialog
  ) {
    super(dialog);
  }

  ngOnInit(): void {

  }

  ngOnDestroy(): void {

  }

  addValueToList(): void {
    console.log(this.selectedValue);
    this.selectedValue = "";
  }

  canDeactivate(): Observable<boolean> {
    // if (this.mainForm.dirty && !this.mainForm.disabled) {
    //   return this.openGenericConfirmDialog('Some changes are detected, if you leave you will lose them. ¿Do you want to continue?', null, false);
    // }
    return of(true);
  }
}


Necesito que me ayudes a modificar mi control para que en el table se vayan añadiendo de forma dinámica en el primer td el valor del mat-autocomplete.
Necesitaré un FormArray para llevar a cabo esto. Ya tengo preparado el parentForm.
Luego los datos los necesitaré en formato dictionary para poder enviarlos a la api.