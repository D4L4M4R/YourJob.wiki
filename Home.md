En:

  it('should set initial values in ngOnInit', () => {
    component.route = {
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
    } as any;

    spyOn(component as any, 'loadInfo');
    spyOn(component.service, 'getEmailTypes').and.returnValue(of([]));

    component.ngOnInit();

    expect(component.countryDelegationId).toBe('123');
    expect(component.ownerCode).toBe('ES');
    expect(component.countryDelegationName).toBe('Test');
    expect(component.orderBy).toBe('Id');
  });

Me dice esto:

Property 'route' is private and only accessible within class 'CountryDelegationEmailComponent'.ts(2341)

y esto:

Property 'service' is private and only accessible within class 'CountryDelegationEmailComponent'.ts(2341)

En:

  it('should call onOwnerChange and onCountryChanged in getCountries', () => {
    const ownersServiceMock = {
      countries$: of([{ code: 'ES', name: 'Spain' }]),
      onOwnerChange: jasmine.createSpy(),
      onCountryChanged: jasmine.createSpy()
    };
    component['ownersService'] = ownersServiceMock;
    component.ownerCode = 'ES';

    component.getCountries();

    expect(component.countryId).toBe('ES');
    expect(ownersServiceMock.onCountryChanged).toHaveBeenCalled();
    expect(ownersServiceMock.onOwnerChange).toHaveBeenCalledWith('ES');
  });

EN la línea:
component['ownersService'] = ownersServiceMock;

Me dice:

Type '{ countries$: Observable<{ code: string; name: string; }[]>; onOwnerChange: Spy<Func>; onCountryChanged: Spy<Func>; }' is missing the following properties from type 'OwnersService': http, authService, ownerComponentQueryParameterSubject, ownerComponentQueryParameterAction$, and 21 more.ts(2740)

y en la línea:

component.getCountries();

me dice:

Property 'getCountries' is private and only accessible within class 'CountryDelegationEmailComponent'.ts(2341)