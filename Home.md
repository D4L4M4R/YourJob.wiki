it('should update allDataModel and navigate on create complete', () => {
  const mockTemplate = { Id: 99 } as EmailTemplate;

  component.allDataModel = {
    countryDelegationEmailModel: {
      ownerCountrySource: 'ES',
      id: 1
    },
    templateConfig: undefined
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


it('should not submit if form is invalid', () => {
  component.templateForm = new FormGroup({}); // sin controles, por tanto inválido
  component.allDataModel = {
    countryDelegationEmailModel: {
      id: 1,
      ownerCountrySource: 'ES'
    },
    templateConfig: {}
  } as any;

  // Mocks defensivos
  const createSpy = spyOn(component['service'], 'createEmailTemplate');
  const completeSpy = spyOn(component as any, 'onCreateComplete');
  const errorSpy = spyOn(component as any, 'onSaveError');

  component.onSubmit();

  expect(createSpy).not.toHaveBeenCalled();
  expect(completeSpy).not.toHaveBeenCalled();
  expect(errorSpy).not.toHaveBeenCalled();
});
