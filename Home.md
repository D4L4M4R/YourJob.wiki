El select tiene que apuntar obligatoriamente a "name"? no podría apuntar a "code"? Lo mismo es lo que está dando problemas:

        <dt class="col-sm-1 text-right">
            <label attr.for="{{'name' + i}}">Name</label>
        </dt>
        <dd class="col-sm-6">
            <select class="form-control"
                    id="{{'name' + i}}"
                    formControlName="name">
                <option [ngValue]="null">-- Select --</option>
                <option *ngFor="let option of restrictionsOptions"
                        [ngValue]="option.key">
                    @if(option.key === 'CustomAttributes'){
                    * {{ friendlyRestrictionNames[option.key] }}
                    }
                    @else {
                    {{ friendlyRestrictionNames[option.key] }}
                    }
                </option>
            </select>


Y el código cómo sería?

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { Form, FormArray, FormGroup, Validators } from '@angular/forms';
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
    //this.formGroup.get(this.formCAKeysName)?.setValue('uno,dos,tres');

    this.formGroup.get('name')?.valueChanges.subscribe((selectedKey: string) => {
      this.validateDuplicateName();

      const code = EnumRestrictions[selectedKey as keyof typeof EnumRestrictions];
      this.formGroup.get('code')?.setValue(code);

      const customAttrCtrl = this.formGroup.get('customAttributes');

      if (selectedKey === 'CustomAttributes') {
        this.isCustomAttributesSelected = true;
        customAttrCtrl?.setValidators([Validators.required]);
      } else {
        this.isCustomAttributesSelected = false;
        customAttrCtrl?.clearValidators();
        customAttrCtrl?.setValue('');
      }

      customAttrCtrl?.updateValueAndValidity();
      this.formGroup.get('name')?.updateValueAndValidity();
    });
    
  }

  removeRestriction(index: number): void {
    this.onRestrictionDeleted.next(index);
  }

  onAddCA(event: MatChipInputEvent): void {
    const value = (event.value || '').trim();
    const currentList = this.customAttributesList;

    if (value && !currentList.includes(value)) {
      const updated = [...currentList, value];
      this.formGroup.patchValue({ customAttributes: updated });
    }

    event.chipInput!.clear();
  }

  onRemoveCA(index: number): void {
    const currentList = this.customAttributesList;
    if (index >= 0 && index < currentList.length) {
      const updated = [...currentList];
      updated.splice(index, 1);
      this.formGroup.patchValue({ customAttributes: updated });
    }
  }

  get customAttributesList(): string[] {
    return this.formGroup.get('customAttributes')?.value || [];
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
