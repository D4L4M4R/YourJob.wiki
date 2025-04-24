Hay algo que no termina de funcionar bien. Cuando tengo valores en CustomAttributes y añado otro, desaparecen los que ya había y se queda el que acabo de añadir.

Esto es como lo tengo ahora:

<div [formGroup]="formGroup">
    <dl class="row">
        <dt class="col-sm-1 text-right">
            <label attr.for="{{'name' + i}}">Name</label>
        </dt>
        <dd class="col-sm-6">
            <select class="form-control"
                    id="{{'name' + i}}"
                    formControlName="name">
                <option [ngValue]="null">-- Select --</option>
                <option *ngFor="let option of restrictionsOptions"
                        [value]="option.key">
                    @if(option.key === 'CustomAttributes'){
                    * {{ friendlyRestrictionNames[option.key] }}
                    }
                    @else {
                    {{ friendlyRestrictionNames[option.key] }}
                    }
                </option>
            </select>
            <div class="row">
                <div *ngIf="isCustomAttributesSelected && !formGroup.get('name')?.hasError('duplicate')">
                    <div class="col">
                        <h4>Custom Attributes Keys</h4>
                        <mat-form-field>
                            <mat-chip-grid #chipListModel>
                                <mat-chip-row *ngFor="let ca of customAttributesList; let i=index"
                                              [editable]="true"
                                              [removable]="true"
                                              (removed)="onRemoveCA(i)">
                                    {{ca}}
                                    <button matChipRemove
                                            [attr.aria-label]="'remove ' + ca">
                                        <mat-icon>cancel</mat-icon>
                                    </button>
                                </mat-chip-row>
                                <input [matChipInputFor]="chipListModel"
                                       placeholder="Write a new key..."
                                       [matChipInputSeparatorKeyCodes]="separatorKeysCodes"
                                       [matChipInputAddOnBlur]="true"
                                       (matChipInputTokenEnd)="onAddCA($event)">
                            </mat-chip-grid>
                        </mat-form-field>
                        <input type="hidden"
                               formControlName="customAttributes" />
                    </div>
                </div>
            </div>
            <div *ngIf="formGroup.get('name')?.hasError('duplicate')"
                 class="text-danger">
                This restriction value is duplicated
            </div>
            <div *ngIf="formGroup.get('name')?.hasError('required') && formGroup.get('name')?.touched"
                 class="text-danger">
                This value is required
            </div>
        </dd>
        <dt class="col-sm-2 text-right">
            <label attr.for="{{'required' + i}}">Required</label>
        </dt>
        <dd class="col-sm-1">
            <div class="checkbox">
                <label>
                    <input type="checkbox"
                           formControlName="required"
                           id="{{'required' + i}}" />
                </label>
            </div>
        </dd>
        <dd class="col-sm-1 text-right">
            <a id="btnRemove"
               class="btn btn-toolbar"
               (click)="removeRestriction(i)">
                <span class="bi bi-x"></span>
            </a>
        </dd>
    </dl>
</div>



import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { Form, FormArray, FormGroup } from '@angular/forms';
import { EnumRestrictions } from '../../marketpalce-delegation';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { MatChipInputEvent } from '@angular/material/chips';

@Component({
  selector: 'pm-restrictions',
  templateUrl: './restrictions.component.html',
})
export class RestrictionsComponent implements OnInit {
  @Input() i: number = 0;
  @Input() formGroup!: FormGroup;
  @Output() onRestrictionDeleted = new EventEmitter();

  restrictionsOptions: { key: string, value: number }[] = [];
  friendlyRestrictionNames: { [key: string]: string } = {};

  readonly separatorKeysCodes: number[] = [ENTER, COMMA];
  isCustomAttributesSelected: boolean = false;
  customAttributesKeysArray: string[] = [];

  private formCAKeysName: string = 'customAttributes';

  constructor() { }

  ngOnInit(): void {
    this.restrictionsOptions = Object.keys(EnumRestrictions)
      .filter(key => isNaN(Number(key)))
      .map(key => ({ key: key, value: EnumRestrictions[key as keyof typeof EnumRestrictions] }));

    this.friendlyRestrictionNames = {};

    for (const key in EnumRestrictions) {
      if (isNaN(Number(key))) {
        this.friendlyRestrictionNames[key] = this.addSpaces(key);
      }
    }

    //Inicializo con valores de prueba
    this.formGroup.get(this.formCAKeysName)?.setValue('uno,dos,tres');

    this.formGroup.get('name')?.valueChanges.subscribe((selectedKey: string) => {
      this.validateDuplicateName();

      const code = EnumRestrictions[selectedKey as keyof typeof EnumRestrictions];
      this.formGroup.get('code')?.setValue(code);

      console.log(selectedKey);

      this.isCustomAttributesSelected = selectedKey === 'CustomAttributes';

      console.log(this.isCustomAttributesSelected);
    });
  }

  removeRestriction(index: number): void {
    this.onRestrictionDeleted.next(index);
  }

  onAddCA(event: MatChipInputEvent): void {
    const value = (event.value || '').trim();
    if (value && value !== '') {
      let array = [...this.customAttributesKeysArray];
      if (array.find(p => p === value) === undefined) {
        array.push(value);
        this.formGroup.patchValue(
          {
            customAttributes: array.join(',')
          }
        );
        this.updateArray();
      }
    }
    // Clear the input value
    event.chipInput!.clear();
  }

  onRemoveCA(index: number): void {
    if (index >= 0) {
      let newArray = [...this.customAttributesKeysArray];
      newArray.splice(index, 1);
      let newValue = newArray.join(',');
      this.formGroup.patchValue(
        {
          customAttributes: newValue
        }
      );
      this.updateArray();
    }
  }

  updateArray() {
    if (this.formGroup.get(this.formCAKeysName)?.value)
      this.customAttributesKeysArray = this.splitCustomAttributes(this.formGroup.get(this.formCAKeysName)?.value);
    else
      this.customAttributesKeysArray = [];
  }

  splitCustomAttributes(customAttributes: string): string[] {
    const result: string[] = [];
    if (customAttributes) {
      let parts = customAttributes.split(',');
      parts.forEach((p) => {
        if (p && p !== '')
          result.push(p);
      });
    }
    return result;
  }

  get customAttributesList(): string[] {
    const value = this.formGroup.get(this.formCAKeysName)?.value;
    return value
      ? value.split(',').map((attr: string) => attr.trim()).filter(Boolean)
      : [];
  }

  private addSpaces(text: string): string {
    return text.replace(/([a-z])([A-Z])/g, '$1 $2');
  }

  private validateDuplicateName(): void {
    const parentArray = this.formGroup.parent as FormArray;
    if (!parentArray) return;

    const currentValue = this.formGroup.get('name')?.value;
    const ocurrences = parentArray.controls.filter(group =>
      group.get('name')?.value === currentValue
    );

    if (ocurrences.length > 1) {
      this.formGroup.get('name')?.setErrors({ duplicate: true });
    }
    else {
      const errors = this.formGroup.get('name')?.errors;
      if (errors && errors['duplicate']) {
        delete errors['duplicate'];
        if (Object.keys(errors).length === 0) {
          this.formGroup.get('name')?.setErrors(null);
        }
        else {
          this.formGroup.get('name')?.setErrors(errors);
        }
      }
    }
  }
}
