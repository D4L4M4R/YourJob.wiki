checkDuplicateSaleId(): boolean {
  const pricingId = this.parentForm.get('pricingId')?.value;

  return this.salePrices.some((p, index) => {
    const isSameIndex = index === this.currentIndex;
    return !isSameIndex && p.pricingId === pricingId;
  });
}



checkDuplicateSalePricing(): boolean {
  const price = this.parentForm.get('price')?.value;
  const type = this.parentForm.get('type')?.value;

  return this.salePrices.some((p, index) => {
    const isSameIndex = index === this.currentIndex;
    const sameType = p.type === type;
    const samePrice = p.price === price;
    return !isSameIndex && (sameType || samePrice);
  });
}
