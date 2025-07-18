it('should call updateCountry on onSubmit if existing country', () => {
  component.ownerCode = 'ES';
  component.initReactiveForm();

  // Simula país existente
  component.country = {
    OwnerCode: 'ES',
    CountryCode: 'FR',
    Name: 'France',
    Locale: 'fr',
    Active: true,
    UseIDFFunnel: false
  } as any;

  component.countryForm.setValue({
    countryCode: 'FR',
    name: 'France',
    locale: 'fr',
    active: true,
    useIDFFunnel: false
  });

  const updatedCountry = new Country('ES', 'FR', 'France', 'fr', true, false);
  mockService.updateCountry.and.returnValue(of(updatedCountry));
  spyOn(component as any, 'onSaveComplete');

  component.onSubmit();

  expect(mockService.updateCountry).toHaveBeenCalled();
  expect((component as any).onSaveComplete).toHaveBeenCalledWith(updatedCountry);
});
