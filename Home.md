it('should navigate to manage page if templateConfig.Id is defined on onClickBack()', () => {
  component.onClickBack();

  expect(routerSpy.navigate).toHaveBeenCalledWith([
    'owners',
    'ES',
    'countryDelegationEmailWizard',
    '123',
    'TEMPLATE_ID',
    'manage'
  ]);
});

it('should navigate to countryDelegations page on onClickFinish()', () => {
  component.onClickFinish();

  expect(routerSpy.navigate).toHaveBeenCalledWith([
    'owners',
    'ES',
    'countryDelegations',
    '123'
  ]);
});
