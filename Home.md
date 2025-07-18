it('should map country form to model', () => {
  component.ownerCode = 'ES';
  component.initReactiveForm();
  component.countryForm.setValue({
    countryCode: 'FR',
    name: 'France',
    locale: 'fr',
    active: true,
    useIDFFunnel: false
  });

  const result = component.mapCountry(component.countryForm);

  expect(result.Name).toBe('France');
  expect(result.Locale).toBe('fr');
  expect(result.OwnerCode).toBe('ES');
});


{
  provide: MatDialog,
  useValue: jasmine.createSpyObj('MatDialog', ['open'])
}



it('should call saveCountry on onSubmit if new country', () => {
  component.ownerCode = 'ES';
  component.initReactiveForm();
  component.country = new Country(); // Sin CountryCode
  component.countryForm.setValue({
    countryCode: 'FR',
    name: 'France',
    locale: 'fr',
    active: true,
    useIDFFunnel: false
  });

  const mockCountry = new Country('ES', 'FR', 'France', 'fr', true, false);
  mockService.saveCountry.and.returnValue(of(mockCountry));
  spyOn(component as any, 'onSaveComplete');

  component.onSubmit();

  expect(mockService.saveCountry).toHaveBeenCalled();
  expect((component as any).onSaveComplete).toHaveBeenCalledWith(mockCountry);
});
