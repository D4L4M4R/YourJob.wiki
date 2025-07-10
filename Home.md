it('should correctly map offers from form values to OfferModelApi objects', () => {
  const offerFormGroup = component.buildOffer({
    amount: '1000',
    financeMode: 'Cash',
    type: 'Cash',
    minPrice: '500',
    maxPrice: '1500',
    fuelTypes: '',
    make: 'Toyota',
    model: '',
    location: '',
    offersTextFields: [{
      culture: 'es', label: 'Label', disclaimer: 'Disclaimer',
      cultureError: undefined,
      labelError: undefined,
      disclaimerError: undefined,
      offerId: undefined,
      index: undefined
    }],
    campaignId: '',
    index: ''
  });

  // Tipar correctamente el FormArray
  const formArray = component.manageForm.get('specialOffersFields') as FormArray;
  formArray.clear(); // Para asegurarte de que está vacío antes de empezar
  formArray.push(offerFormGroup);

  // Rellenar chips (esto es esencial para que se construyan los campos del modelo correctamente)
  component.chips.offerChips = [{
    fuels: ['diesel'],
    models: ['Corolla'],
    locations: ['Madrid']
  }];

  const mappedOffers = component.MapOffers();

  expect(mappedOffers.length).toBeGreaterThan(0);
  expect(mappedOffers[0]).toBeDefined();
  expect(mappedOffers[0].make).toBe('Toyota');
  expect(mappedOffers[0].fuelTypes).toBe('diesel');
  expect(mappedOffers[0].model).toBe('Corolla');
  expect(mappedOffers[0].location).toBe('Madrid');
});
