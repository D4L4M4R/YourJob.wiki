el test:

  it('should not submit if form is invalid', () => {
    component.templateForm = new FormGroup({});

    component.allDataModel = {
      countryDelegationEmailModel: {
        id: 1,
        ownerCountrySource: 'ES'
      },
      templateConfig: {}
    } as any;

    const returnValue: EmailTemplate = {
      Id: undefined,
      countryDelegationEmailId: undefined,
      blobStorage: undefined,
      ccMail: undefined,
      ccoMail: undefined,
      code: undefined,
      subject: undefined,
      templateId: undefined,
      templateName: undefined,
      toMail: undefined,
      toName: undefined,
      variables: undefined,
      ownerCountrySource: undefined,
      countryCountrySource: undefined,
      countryName: undefined,
      locale: undefined,
      enable: false,
      variableList: []
    };

    const createSpy = spyOn(component['service'], 'createEmailTemplate').and.returnValue(of(returnValue));

    component.onSubmit();

    expect(createSpy).not.toHaveBeenCalled();
  });

Me dice esto:

[EditCountryDelegationEmailWizardComponent](http://localhost:9876/context.html?spec=EditCountryDelegationEmailWizardComponent) > [should not submit if form is invalid](http://localhost:9876/context.html?spec=EditCountryDelegationEmailWizardComponent%20should%20not%20submit%20if%20form%20is%20invalid)
Expected spy createEmailTemplate not to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/wizard/1-editCountryDelegationEmail-wizard/edit-countryDelegationEmail-wizard.component.spec.ts:216:27)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)