En el test:

  it('should not submit if form is invalid', () => {
    component.templateForm = new FormGroup({});

    component.allDataModel = {
      countryDelegationEmailModel: {
        id: 1,
        ownerCountrySource: 'ES'
      },
      templateConfig: {}
    } as any;

    const createSpy = spyOn(component['service'], 'createEmailTemplate').and.returnValue(of({}));

    component.onSubmit();

    expect(createSpy).not.toHaveBeenCalled();
  });

En 

const createSpy = spyOn(component['service'], 'createEmailTemplate').and.returnValue(of({}));

Me dice esto:

Argument of type 'Observable<{}>' is not assignable to parameter of type 'Observable<EmailTemplate | EntityTrackerError>'.
  Type '{}' is not assignable to type 'EmailTemplate | EntityTrackerError'.ts(2345)