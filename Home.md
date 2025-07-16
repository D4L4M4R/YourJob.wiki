  it('should set initial values in ngOnInit', () => {
    component.route = {
      parent: { data: of({}) },
      snapshot: {
        paramMap: {
          get: (key: string) => {
            if (key === 'id') return '123';
            if (key === 'code') return 'ES';
            return '';
          }
        }
      },
      queryParams: of({ cdName: 'Test' })
    } as any;

    spyOn(component as any, 'loadInfo');
    spyOn(component.service, 'getEmailTypes').and.returnValue(of([]));

    component.ngOnInit();

    expect(component.countryDelegationId).toBe('123');
    expect(component.ownerCode).toBe('ES');
    expect(component.countryDelegationName).toBe('Test');
    expect(component.orderBy).toBe('Id');
  });

Me da esto:

Property 'route' is private and only accessible within class 'CountryDelegationEmailComponent'.ts(2341)

Property 'service' is private and only accessible within class 'CountryDelegationEmailComponent'.ts(2341)