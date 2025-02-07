expect(component.campaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();

    // Además, se deben resetear (vaciar) los formularios:
    expect((component.mainForm.get('lease') as FormArray).length).toBe(0);
    expect((component.mainForm.get('loan') as FormArray).length).toBe(0);
    // Para el form de sale se espera que, tras resetear, los valores sean nulos
    expect((component.mainForm.get('sale') as FormGroup).value).toEqual({
      pricingId: null,
      price: null,
      priceExcludingTaxes: null,
      vat: null
    });