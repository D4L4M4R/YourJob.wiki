it('should not submit if form is invalid', () => {
  component.templateForm = new FormGroup({}); // Vacío = inválido

  component.allDataModel = {
    countryDelegationEmailModel: {
      id: 1,
      ownerCountrySource: 'ES'
    },
    templateConfig: {}
  } as any;

  // Mock defensivo para evitar error si se llama por error
  const createSpy = spyOn(component['service'], 'createEmailTemplate').and.returnValue(of({}));

  // Ejecutar
  component.onSubmit();

  // Asegurar que no se ha llamado
  expect(createSpy).not.toHaveBeenCalled();
});


it('should update allDataModel and navigate on create complete', () => {
  const mockTemplate = { Id: 99 } as EmailTemplate;

  component.allDataModel = {
    countryDelegationEmailModel: {
      id: 1,
      ownerCountrySource: 'ES'
    },
    templateConfig: {} // puede estar definido o no
  } as any;

  const openDialogSpy = spyOn(component as any, 'openDialog');
  const navigateSpy = spyOn(component['router'], 'navigate');

  component.onCreateComplete(mockTemplate);

  expect(component.allDataModel.templateConfig).toBe(mockTemplate);
  expect(openDialogSpy).toHaveBeenCalledWith('Email template saved correctly');
  expect(navigateSpy).toHaveBeenCalledWith([
    'owners',
    'ES',
    'countryDelegationEmailWizard',
    1,
    99,
    'manage'
  ]);
});
