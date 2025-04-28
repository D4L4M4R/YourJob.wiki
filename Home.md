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

  // SUSCRIPCIÓN A CAMBIOS
  this.formGroup.get('name')?.valueChanges.subscribe((selectedKey: string) => {
    this.onNameChanged(selectedKey);
  });

  // ⚡ MUY IMPORTANTE: inicializarlo para el valor que YA TIENE ahora mismo
  const initialSelectedKey = this.formGroup.get('name')?.value;
  if (initialSelectedKey) {
    this.onNameChanged(initialSelectedKey);
  }
}



private onNameChanged(selectedKey: string) {
  this.validateDuplicateName();

  const code = EnumRestrictions[selectedKey as keyof typeof EnumRestrictions];
  this.formGroup.get('code')?.setValue(code, { emitEvent: false }); // 👈 evitar bucle infinito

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
  this.formGroup.get('name')?.updateValueAndValidity();
}
