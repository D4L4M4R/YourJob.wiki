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
  // form inválido
  component.templateForm = new FormGroup({});
  component.allDataModel = {
    templateConfig: {},
    countryDelegationEmailModel: { id: 1, ownerCountrySource: 'ES' }
  } as any;

  const createSpy = spyOn(component['service'], 'createEmailTemplate');
  const completeSpy = spyOn(component as any, 'onComplete');

  component.onSubmit();

  expect(createSpy).not.toHaveBeenCalled();
  expect(completeSpy).not.toHaveBeenCalled();
});
