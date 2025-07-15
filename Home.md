it('should initialize the reactive form with given template fields', () => {
  const mockTemplate = {
    templateId: 1,
    subject: 'Subject',
    toMail: 'to@example.com',
    ccMail: '',
    ccoMail: '',
    blobStorage: '',
    enable: true,
    toName: 'Name',
    ownerCountrySource: 'ES',
    countryCountrySource: 'ES',
    code: 'CODE',
    emailTemplateVariables: [],
  };

  component['initReactive'](mockTemplate as any);
  expect(component.templateForm.value.templateId).toBe(1);
  expect(component.templateForm.value.toMail).toBe('to@example.com');
});

it('should navigate back on onClickBack()', () => {
  const routerSpy = spyOn(component['router'], 'navigate');
  component.allDataModel = {
    searchCountryDelegationEmail: {
      owner: 'ES',
      id: 123
    }
  } as any;

  component.onClickBack();
  expect(routerSpy).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationsEmail', 123]);
});

it('should assign countryId onAssignCountry()', () => {
  component.onAssignCountry('DE');
  expect(component.countryId).toBe('DE');
});

it('should assign countryId onNewCriteria()', () => {
  component.onNewCriteria({ countryId: 'FR' });
  expect(component.countryId).toBe('FR');
});

it('should call createEmailTemplate when template has no Id', () => {
  const serviceSpy = jasmine.createSpyObj(['createEmailTemplate']);
  serviceSpy.createEmailTemplate.and.returnValue(of({ Id: 99 }));
  (component as any).service = serviceSpy;
  spyOn(component as any, 'onCreateComplete');

  component.templateForm = component['fb'].group({
    templateId: [1],
    subject: ['Hello'],
    toMail: ['test@example.com'],
    ccMail: [''],
    ccoMail: [''],
    blobStorage: [''],
    enable: [true],
    toName: ['Tester'],
    code: ['CODE'],
    emailTemplateVariables: component['fb'].array([])
  });

  component.allDataModel = {
    countryDelegationEmailModel: { id: 99 },
    templateConfig: { Id: 0 }
  } as any;

  component.onSubmit();

  expect(serviceSpy.createEmailTemplate).toHaveBeenCalled();
});

it('should map template form to EmailTemplate', () => {
  component.templateForm = component['fb'].group({
    templateId: ['1'],
    subject: ['Test Subject'],
    toMail: ['to@mail.com'],
    ccMail: ['cc@mail.com'],
    ccoMail: ['cco@mail.com'],
    blobStorage: ['blob'],
    enable: [true],
    toName: ['Name'],
    code: ['CODE'],
    emailTemplateVariables: component['fb'].array([])
  });

  component.templatesList = [{ id: '1', name: 'Template Name' }] as any;
  component.ownerCode = 'ES';
  component.countryId = 'DE';
  component.allDataModel = {
    templateConfig: { Id: 55, variableList: [], variables: '' },
    countryDelegationEmailModel: { id: 10 }
  } as any;

  const result = component.mapTemplate(component.templateForm);

  expect(result.templateId).toBe('1');
  expect(result.templateName).toBe('Template Name');
  expect(result.ownerCountrySource).toBe('ES');
  expect(result.countryCountrySource).toBe('DE');
});

it('should assign country if only one is available', () => {
  const ownersService = TestBed.inject(OwnersService);
  spyOn(ownersService, 'onCountryChanged');
  component.ownerCode = 'ES';
  (ownersService as any).countries$ = of([{ code: 'ES' }]);

  component.getCountries();
  expect(component.countryId).toBe('ES');
});
