it('should call setFormStatus and setCurrentPricing when editingPrice exists in editItem()', () => {
  const priceData = {
    pricingId: '456',
    price: 120,
    priceExcludingTaxes: 99.17,
    type: 'b2b'
  };

  // Añadirlo al formArray
  const priceFormGroup = new FormGroup({
    pricingId: new FormControl(priceData.pricingId),
    price: new FormControl(priceData.price),
    priceExcludingTaxes: new FormControl(priceData.priceExcludingTaxes),
    type: new FormControl(priceData.type)
  });

  (component.form.get('sale') as FormArray).push(priceFormGroup);

  // Asegurar tipo y estado
  component.pricingType = PricingType.sale;
  component.status = FormStatus.Read;

  // Ejecutar método
  component.editItem(0);

  expect(mockService.setFormStatus).toHaveBeenCalledWith(FormStatus.Edit, PricingType.sale);
  expect(mockService.setCurrentPricing).toHaveBeenCalledWith({
    index: 0,
    data: priceData,
    type: PricingType.sale
  });
});
