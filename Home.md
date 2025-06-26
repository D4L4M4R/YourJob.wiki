Tu solución tampoco valía. Así ya funcionan los 3:

checkDuplicateSalePricing(): boolean {
    const price = Number(this.form.get('price')?.value ?? 0);

    const salePricesArray = this.form?.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const duplicated = salePricesArray.controls.some((ctrl, index) => {
      if (index === this.currentIndex) return false;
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

    const duplicated = salePricesArray.controls.some((ctrl, index) => {
      if (index === this.currentIndex) return false;
      return ctrl.get('type')?.value === type;
    });

    if (duplicated) {
      this.openConfirmDialog(`A sale with the same type ${type} already exists.`, 'Ok', false);
    }

    return duplicated;
  }

  checkDuplicateSaleId(): boolean {
    const pricingId = this.form.get('pricingId')?.value?.trim();
    if (!pricingId) return false;

    const salePricesArray = this.form?.parent?.get('sale') as FormArray;
    if (!salePricesArray) return false;

    const duplicated = salePricesArray.controls.some((ctrl, index) => {
      if (index === this.currentIndex) return false;
      const otherId = ctrl.get('pricingId')?.value?.trim();
      return otherId === pricingId;
    });

    if (duplicated) {
      this.openConfirmDialog('A sale with the same pricingId already exists.', 'Ok', false);
    }

    return duplicated;
  }