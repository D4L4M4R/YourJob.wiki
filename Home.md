checkDuplicateSalePricing(): boolean {
  const price = Number(this.form.get('price')?.value ?? 0);

  const salePricesArray = this.form?.parent?.get('sale') as FormArray;
  if (!salePricesArray) return false;

  const currentIndex = salePricesArray.controls.findIndex(ctrl => ctrl === this.form);
  if (currentIndex === -1) return false;

  const duplicated = salePricesArray.controls.some((ctrl, index) => {
    if (index === currentIndex) return false;
    return Number(ctrl.get('price')?.value ?? 0) === price;
  });

  if (duplicated) {
    this.openConfirmDialog('A sale with the same price already exists.', 'Ok', false);
  }

  return duplicated;
}


checkDuplicateSaleType(): boolean {
  const type = this.form.get('type')?.value;

  const salePricesArray = this.form?.parent?.get('sale') as FormArray;
  if (!salePricesArray) return false;

  const currentIndex = salePricesArray.controls.findIndex(ctrl => ctrl === this.form);
  if (currentIndex === -1) return false;

  const duplicated = salePricesArray.controls.some((ctrl, index) => {
    if (index === currentIndex) return false;
    return ctrl.get('type')?.value === type;
  });

  if (duplicated) {
    this.openConfirmDialog(`A sale with the same type ${type} already exists.`, 'Ok', false);
  }

  return duplicated;
}
