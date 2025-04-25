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
    customAttrCtrl?.setValue(''); // opcional: limpiar contenido
  }

  customAttrCtrl?.updateValueAndValidity();
});
