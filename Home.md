it('should set correct step values for step 2', () => {
  component.SetStep(2);
  expect(component.step1).toBe('finish');
  expect(component.step2).toBe('active');
  expect(component.step3).toBe('finish');
});

it('should set correct step values for step 3', () => {
  component.SetStep(3);
  expect(component.step1).toBe('finish');
  expect(component.step2).toBe('finish');
  expect(component.step3).toBe('active');
});

it('should set steps to disabled for unknown step', () => {
  component.SetStep(99);
  expect(component.step1).toBe('disabled');
  expect(component.step2).toBe('disabled');
  expect(component.step3).toBe('disabled');
});

it('should navigate if user confirms dialog on start', () => {
  const dialogRefSpyObj = jasmine.createSpyObj({ afterClosed: of(true), close: null });
  const dialogSpy = spyOn(TestBed.inject(MatDialog), 'open').and.returnValue(dialogRefSpyObj);

  const routerSpy = spyOn(TestBed.inject(Router), 'navigate');

  component.allDataModel = {
    templateConfig: {
      ownerCountrySource: 'ES',
      countryDelegationEmailId: 1,
      Id: 2
    }
  } as any;

  component.onClickStart();

  expect(dialogSpy).toHaveBeenCalled();
  expect(routerSpy).toHaveBeenCalledWith(['/countryDelegationEmailWizard/', 'ES', 1, 2]);
});
