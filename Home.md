it('should reset form, navigate and show dialog on save complete', () => {
  const partnerMock = new Partner(
    '123',
    'CODE123',
    'Partner Name',
    'es',
    'ES',
    'http://url.com',
    false,
    {},
    'tenant123',
    false
  );

  const routerSpy = spyOn(component['router'], 'navigate');
  const dialogSpy = spyOn(component as any, 'openDialog');

  // Preparamos el formulario con algún valor para asegurarnos que se limpia
  component.partnersForm.patchValue({ name: 'test' });

  // Establecer partner
  component.partner = partnerMock;

  component.onSaveComplete(partnerMock);

  expect(component.partnersForm.value.name).toBeFalsy(); // reseteado
  expect(routerSpy).toHaveBeenCalledWith(['/partners']);
  expect(dialogSpy).toHaveBeenCalledWith('Partner CODE123 saved correctly');
});
