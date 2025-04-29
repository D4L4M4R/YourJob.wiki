<select class="form-control"
        id="{{'code' + i}}"
        formControlName="code">
    <option [ngValue]="null">-- Select --</option>
    <option *ngFor="let option of restrictionsOptions"
            [ngValue]="option.value">
        @if(option.key === 'CustomAttributes'){
        * {{ friendlyRestrictionNames[option.key] }}
        }
        @else {
        {{ friendlyRestrictionNames[option.key] }}
        }
    </option>
</select>




this.formGroup.get('code')?.valueChanges.subscribe((selectedCode: number) => {
  this.validateDuplicateCode();

  // Buscamos el nombre (key) a partir del código
  const selectedKey = Object.keys(EnumRestrictions)
    .find(key => EnumRestrictions[key as keyof typeof EnumRestrictions] === selectedCode);

  if (selectedKey) {
    this.formGroup.get('name')?.setValue(selectedKey);
  }

  const customAttrCtrl = this.formGroup.get('customAttributes');

  if (selectedKey === 'CustomAttributes') {
    this.isCustomAttributesSelected = true;
    customAttrCtrl?.setValidators([Validators.required]);
  } else {
    this.isCustomAttributesSelected = false;
    customAttrCtrl?.clearValidators();
    customAttrCtrl?.setValue([]);
  }

  customAttrCtrl?.updateValueAndValidity();
});







private validateDuplicateCode(): void {
  const parentArray = this.formGroup.parent as FormArray;
  if (!parentArray) return;

  const currentValue = this.formGroup.get('code')?.value;
  const ocurrences = parentArray.controls.filter(group =>
    group.get('code')?.value === currentValue
  );

  if (ocurrences.length > 1) {
    this.formGroup.get('code')?.setErrors({ duplicate: true });
  }
  else {
    const errors = this.formGroup.get('code')?.errors;
    if (errors && errors['duplicate']) {
      delete errors['duplicate'];
      if (Object.keys(errors).length === 0) {
        this.formGroup.get('code')?.setErrors(null);
      }
      else {
        this.formGroup.get('code')?.setErrors(errors);
      }
    }
  }
}
