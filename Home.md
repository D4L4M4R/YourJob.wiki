checkDuplicateSaleId(): boolean {
  const pricingId = this.form.get('pricingId')?.value?.trim();
  if (!pricingId) return false;

  const salePricesArray = this.form?.parent?.get('sale') as FormArray;
  if (!salePricesArray) return false;

  const currentIndex = salePricesArray.controls.findIndex(ctrl => ctrl === this.form);
  if (currentIndex === -1) return false;

  const duplicated = salePricesArray.controls.some((ctrl, index) => {
    if (index === currentIndex) return false;
    return ctrl.get('pricingId')?.value?.trim() === pricingId;
  });

  if (duplicated) {
    this.openConfirmDialog('A sale with the same pricingId already exists.', 'Ok', false);
  }

  return duplicated;
}
