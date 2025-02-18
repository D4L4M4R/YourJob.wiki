Estoy llamando al método:

  addValueToList(): void {
    if (this.selectedValue) {
      const key = this.getEnumKeyByValue(this.selectedValue);
      if (!key) return;

      const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);

      if (exists) {
        this.openDialog(`This attribute '${this.selectedValue}' is already in the list.`);
      } else {
        console.log("Añadimos el valor");
        this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: [''] }));
        this.selectedValue = '';
      }
    }
  }

Y me muestra el mensaje por consola "Añadimos el valor", pero visualmente no aparece el nuevo elemento. De hecho cuando vuelvo a llamar con el mismo valor, me dice que ya está en la lista. ¿por qué?

Este es mi html:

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