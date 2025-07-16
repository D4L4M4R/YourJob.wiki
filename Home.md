it('should set initial values in ngOnInit', () => {
  const mockRoute = {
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
  };

  const mockService = jasmine.createSpyObj('CountryDelegationEmailService', ['getEmailTypes']);
  mockService.getEmailTypes.and.returnValue(of([]));

  TestBed.overrideProvider(ActivatedRoute, { useValue: mockRoute });
  TestBed.overrideProvider(CountryDelegationEmailService, { useValue: mockService });

  const fixture = TestBed.createComponent(CountryDelegationEmailComponent);
  const component = fixture.componentInstance;
  spyOn(component as any, 'loadInfo'); // método privado
  fixture.detectChanges(); // <-- esto llama a ngOnInit

  expect(component.countryDelegationId).toBe('123');
  expect(component.ownerCode).toBe('ES');
  expect(component.countryDelegationName).toBe('Test');
  expect(component.orderBy).toBe('Id');
});
