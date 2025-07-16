it('should call onOwnerChange and onCountryChanged in getCountries', () => {
  const mockOwnersService = {
    countries$: of([{ code: 'ES', name: 'Spain' }]),
    onOwnerChange: jasmine.createSpy('onOwnerChange'),
    onCountryChanged: jasmine.createSpy('onCountryChanged')
  };

  // Inyectar el mock a la propiedad privada
  // @ts-ignore
  component['ownersService'] = mockOwnersService;
  component.ownerCode = 'ES';

  // Llamar al método privado mediante cast
  (component as any).getCountries();

  expect(component.countryId).toBe('ES');
  expect(mockOwnersService.onCountryChanged).toHaveBeenCalledWith('ES', [{ code: 'ES', name: 'Spain' }]);
  expect(mockOwnersService.onOwnerChange).toHaveBeenCalledWith('ES');
});
