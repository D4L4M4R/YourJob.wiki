it('should update allDataModel and navigate on create complete', () => {
  const mockTemplate = { Id: 99 } as EmailTemplate;

  component.allDataModel = {
    countryDelegationEmailModel: { ownerCountrySource: 'ES', id: 1 },
    templateConfig: undefined
  } as any;

  spyOn(component as any, 'openDialog');
  const navigateSpy = spyOn(component['router'], 'navigate');

  component.onCreateComplete(mockTemplate);

  expect(component.allDataModel.templateConfig).toBe(mockTemplate);
  expect((component as any).openDialog).toHaveBeenCalledWith('Email template saved correctly');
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
  component.templateForm = new FormGroup({}); // vacío, por tanto inválido

  const serviceSpy = spyOn(component['service'], 'createEmailTemplate');
  const completeSpy = spyOn(component as any, 'onComplete');

  component.onSubmit();

  expect(serviceSpy).not.toHaveBeenCalled();
  expect(completeSpy).not.toHaveBeenCalled();
});
