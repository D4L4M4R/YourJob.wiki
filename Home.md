checkDuplicateSalePricing(): boolean {
  const type = this.form.get('type')?.value;
  const price = Number(this.form.get('price')?.value ?? 0);
  const pricingId = this.form.get('pricingId')?.value;

  const salePricesArray = this.form!.parent?.get('sale') as FormArray;
  if (!salePricesArray) return false;

  const salePrices = salePricesArray.value as SalePriceDetail[];

  // Buscar si hay otro con el mismo type o el mismo price (ignorando el actual)
  const duplicated = salePrices.some((pricingDetail: SalePriceDetail) => {
    const isDifferentItem = pricingDetail.pricingId !== pricingId;

    const sameType = pricingDetail.type === type;
    const samePrice = Number(pricingDetail.price) === price;

    return isDifferentItem && (sameType || samePrice);
  });

  return duplicated;
}




Paso 2: Adaptar savePricing() para evitar duplicados

if (this.pricingType == PricingType.sale) {
  if (!this.checkDuplicateSalePricing()) {
    const pricingData = this.form.value as SalePriceDetail;
    this.saveItem(pricingData);
  }
}



if (!this.checkDuplicateSalePricing()) {
  const pricingData = this.form.value as SalePriceDetail;
  this.saveItem(pricingData);
} else {
  this.openConfirmDialog('A pricing with the same price already exists.', 'Ok', false).subscribe();
}
