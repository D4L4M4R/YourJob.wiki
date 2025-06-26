checkDuplicateSaleId(): boolean {
  const pricingId = this.form.get('pricingId')?.value?.trim();
  if (!pricingId) return false;

  const salePricesArray = this.form?.parent?.get('sale') as FormArray;
  if (!salePricesArray) return false;

  // Obtener el índice del form actual
  const currentIndex = salePricesArray.controls.findIndex(ctrl => ctrl === this.form);

  // Buscar duplicados excepto el índice actual
  const duplicated = salePricesArray.controls.some((ctrl, index) => {
    if (index === currentIndex) return false;
    const otherId = ctrl.get('pricingId')?.value?.trim();
    return otherId === pricingId;
  });

  if (duplicated) {
    this.openConfirmDialog('A sale with the same pricingId already exists.', 'Ok', false);
  }

  return duplicated;
}
