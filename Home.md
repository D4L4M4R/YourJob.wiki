it('should set initial values in ngOnInit', () => {
  // @ts-ignore
  component['route'] = {
    parent: { data: of({}) },
    snapshot: {
      paramMap: {
        get: (key: string) => {
          if (key === 'id') return '123';
          if (key === 'code') return 'ES';
        }
      }
    },
    queryParams: of({ cdName: 'Test' })
  };

  spyOn(component as any, 'loadInfo');
  spyOn(component['service'], 'getEmailTypes').and.returnValue(of([]));

  component.ngOnInit();

  expect(component.countryDelegationId).toBe('123');
  expect(component.ownerCode).toBe('ES');
  expect(component.countryDelegationName).toBe('Test');
  expect(component.orderBy).toBe('Id');
});
