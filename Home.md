it('should update criteria and reset paginator on changeCriteria', () => {
  component.orderCriteria = new OrdersCriteria('ES', '', '', '', '', '', '', '', '', '', '', '', '', '', '', 0, 10, '', '', '', '', []);
  spyOn(mockedTypedService, 'criteriaChanged');
  component.onChangeCriteria('VALIDATED');
  expect(component.currentStatus).toBe('VALIDATED');
  expect(mockedTypedService.criteriaChanged).toHaveBeenCalled();
});

it('should reset paginator and call buildSummaryTabs on onPerformSearch', () => {
  spyOn<any>(component, 'buildSummaryTabs');
  component.onPerformSearch();
  expect(component.pageIndex).toBe(0);
  expect((component as any).buildSummaryTabs).toHaveBeenCalled();
});


it('should call authService.authorize on authorize', () => {
  const authSpy = jasmine.createSpyObj('AuthService', ['authorize']);
  authSpy.authorize.and.returnValue(true);
  (component as any).authService = authSpy;

  const result = component.authorize(1); // ejemplo con PolicyTypes. Adjusta según enum
  expect(result).toBeTrue();
  expect(authSpy.authorize).toHaveBeenCalledWith(1);
});

it('should update state and call buildSummaryTabs on onChangeOrdersCancellations', () => {
  const event = { checked: true } as MatCheckboxChange;
  spyOn<any>(component, 'buildSummaryTabs');
  component.onChangeOrdersCancellations(event);
  expect(component.isOrdersCancellations).toBeTrue();
  expect(component.currentStatus).toBeUndefined();
  expect((component as any).buildSummaryTabs).toHaveBeenCalled();
});

it('should update form as dirty if data is different in onNewCriteria', () => {
  component.form = { form: jasmine.createSpyObj('NgForm', ['markAsDirty']) } as any;
  component.ownerId = 'OLD';
  component.countryId = 'OLD';
  component.marketplaceId = 'OLD';

  component.onNewCriteria({ ownerId: 'NEW', countryId: 'NEW', marketplaceId: 'NEW' });

  expect(component.ownerId).toBe('NEW');
  expect(component.countryId).toBe('NEW');
  expect(component.marketplaceId).toBe('NEW');
  expect(component.form?.form.markAsDirty).toHaveBeenCalled();
});
