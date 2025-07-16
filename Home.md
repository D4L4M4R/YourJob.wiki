it('should navigate to create template on onTemplateCreate', () => {
  component.ownerCode = 'ES';
  component.countryDelegationId = '123';

  const routerSpy = spyOn(component['router'], 'navigate');

  component.onTemplateCreate();

  expect(routerSpy).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 0]);
});

it('should navigate to edit template on onTemplateEdit', () => {
  component.ownerCode = 'ES';
  component.countryDelegationId = '123';

  const routerSpy = spyOn(component['router'], 'navigate');

  component.onTemplateEdit(99);

  expect(routerSpy).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 99]);
});
