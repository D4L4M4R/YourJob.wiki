checkDuplicateSalePricing(): boolean {
    const price = Number(this.form.get('price')?.value ?? 0);
    const pricingId = this.form.get('pricingId')?.value;

    const salePricesArray = this.form!.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const salePrices = salePricesArray.value as SalePriceDetail[];

    const duplicatedPrice = salePrices.some((pricingDetail: SalePriceDetail) => {
      const isDifferentItem = pricingDetail.pricingId !== pricingId;
      return isDifferentItem && Number(pricingDetail.price) === price;
    });

    if (duplicatedPrice)
      this.openConfirmDialog('A sale with the same price already exists.', 'Ok', false);

    return duplicatedPrice;
  }


  checkDuplicateSaleType(): boolean {
    const type = this.form.get('type')?.value;
    const pricingId = this.form.get('pricingId')?.value;

    const salePricesArray = this.form!.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const salePrices = salePricesArray.value as SalePriceDetail[];

    const duplicatedType = salePrices.some((pricingDetail: SalePriceDetail) => {
      const isDifferentItem = pricingDetail.pricingId !== pricingId;
      return isDifferentItem && pricingDetail.type === type;
    });

    if (duplicatedType)
      this.openConfirmDialog(`A sale with the same type ${type} already exists.`, 'Ok', false);

    return duplicatedType;
  }
