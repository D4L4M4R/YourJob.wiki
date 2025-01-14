openModal(event: MouseEvent, pricingType: PricingType): void {
  const buttonRect = (event.target as HTMLElement).getBoundingClientRect();

  let dataToShowInModal: any;

  switch (pricingType) {
    case PricingType.lease:
      dataToShowInModal = this.campaignPricings;
      break;
    case PricingType.loan:
      dataToShowInModal = this.campaignLoanPrices;
      break;
    case PricingType.sale:
      dataToShowInModal = (!!this.campaignSalePrices && this.campaignSalePrices.length > 0) 
        ? this.campaignSalePrices[0] 
        : undefined;
      break;
  }

  this.subModal = this.popupService.openPopup(
    `Global ${PricingType[pricingType]} pricings`,
    pricingType,
    dataToShowInModal,
    buttonRect.bottom,
    buttonRect.left
  ).subscribe({
    next: (data: any) => {
      console.log('El modal me dice que clone esto:', data);

      switch (pricingType) {
        case PricingType.lease:
          // Antes de agregarlo, verificamos duplicados
          this.addLeasePriceIfNotDuplicate(data);
          // Llamada al servicio (si procede)
          this.marketPricingsService.setSingleLeasePrice(this.marketplaceId!, data as PricingDetail);
          break;

        case PricingType.loan:
          // Antes de agregarlo, verificamos duplicados
          this.addLoanPriceIfNotDuplicate(data);
          // Llamada al servicio (si procede)
          this.marketPricingsService.setSingleLoanPrice(this.marketplaceId!, data as PricingDetail);
          break;

        case PricingType.sale:
          // Sustituimos lo que haya en saleForm
          this.updateSalePrice(data);
          // Llamada al servicio (si procede)
          this.marketPricingsService.setSalePrice(this.marketplaceId!, data as SalePriceDetail);
          break;
      }
    },
    complete: () => {
      console.log('window closed');
    }
  });
}






/**
 * Agrega un pricing al FormArray de lease si no existe un duplicado
 */
private addLeasePriceIfNotDuplicate(newPricing: PricingDetail): void {
  const formArray = this.leaseForm; // this.mainForm.get('lease') as FormArray

  // Verificamos si existe un item con el mismo pricingId
  // o la misma combinación de downPayment, termInMonths, yearKms
  const isDuplicate = formArray.controls.some(ctrl => {
    const ctrlValue = ctrl.value as PricingDetail;
    return (
      ctrlValue.pricingId === newPricing.pricingId ||
      (
        ctrlValue.downPayment === newPricing.downPayment &&
        ctrlValue.termInMonths === newPricing.termInMonths &&
        ctrlValue.yearKms === newPricing.yearKms
      )
    );
  });

  if (!isDuplicate) {
    // Si no es duplicado, lo agregamos
    this.addFormArrayData(newPricing, formArray);
  } else {
    console.warn('No se agregó el lease pricing porque ya existe uno duplicado');
  }
}

/**
 * Agrega un pricing al FormArray de loan si no existe un duplicado
 */
private addLoanPriceIfNotDuplicate(newPricing: PricingDetail): void {
  const formArray = this.loanForm; // this.mainForm.get('loan') as FormArray

  const isDuplicate = formArray.controls.some(ctrl => {
    const ctrlValue = ctrl.value as PricingDetail;
    return (
      ctrlValue.pricingId === newPricing.pricingId ||
      (
        ctrlValue.downPayment === newPricing.downPayment &&
        ctrlValue.termInMonths === newPricing.termInMonths &&
        ctrlValue.yearKms === newPricing.yearKms
      )
    );
  });

  if (!isDuplicate) {
    this.addFormArrayData(newPricing, formArray);
  } else {
    console.warn('No se agregó el loan pricing porque ya existe uno duplicado');
  }
}

/**
 * Actualiza el saleForm con el objeto recibido
 */
private updateSalePrice(newSalePrice: SalePriceDetail): void {
  this.saleForm.patchValue({
    pricingId: newSalePrice.pricingId,
    price: newSalePrice.price,
    priceExcludingTaxes: newSalePrice.priceExcludingTaxes,
    // Si en tu componente original mantienes el VAT por separado,
    // puedes reasignarlo aquí, ya sea con newSalePrice.vat 
    // o con this.vat, según tu lógica:
    vat: newSalePrice.vat ?? this.vat  
  });
}
