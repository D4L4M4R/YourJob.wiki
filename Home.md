  it('should assign country if only one is available', () => {
    
    component.ownerCode = 'ES';
    ownersServiceMock.countries$ = of([{ code: 'ES' }]);

    component.getCountries();
    expect(component.countryId).toBe('ES');
  });

me dice esto:

Type 'Observable<{ code: string; }[]>' is not assignable to type 'Observable<EntityTrackerError | Country[]>'.
  Type '{ code: string; }[]' is not assignable to type 'EntityTrackerError | Country[]'.
    Type '{ code: string; }[]' is not assignable to type 'Country[]'.
      Type '{ code: string; }' is missing the following properties from type 'Country': name, ownerts(2322)