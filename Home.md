(component.manageForm.get('specialOffersFields') as FormArray).at(0).patchValue({
  amount: '1000',
  financeMode: 'Cash',
  type: 'Cash',
  minPrice: '500',
  maxPrice: '1500',
  fuelTypes: '',
  make: 'Ford',
  model: 'Focus',
  location: 'Madrid',
  offersTextFields: [{ culture: 'es', label: 'Label', disclaimer: 'Disclaimer' }]
});
