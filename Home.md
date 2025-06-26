if (!this.checkDuplicateSalePricing()) {
  const pricingData = this.form.value as SalePriceDetail;
  this.saveItem(pricingData);
} else {
  this.openConfirmDialog('A pricing with the same price already exists.', 'Ok', false).subscribe();
}
