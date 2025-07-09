it('should return marketplaces when ownerChange is triggered', () => {
  const mockResponse = [
    { Name: 'MKT1', MarketplaceId: 1, Id: 100 },
    { Name: 'MKT2', MarketplaceId: 2, Id: 200 }
  ];

  service.marketplaces$.subscribe((marketplaces) => {
    // Type guard to check if it's an array
    if (Array.isArray(marketplaces)) {
      expect(marketplaces.length).toBe(2);
      expect(marketplaces[0].name).toBe('MKT2'); // Sorted descending
      expect(marketplaces[0].code).toBe('100');  // code = Id (not MarketplaceId)
    } else {
      fail('Expected marketplaces to be an array');
    }
  });

  service.onOwnerChange('owner123', true);
  const req = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}MarketplaceDelegations`);
  expect(req.request.method).toBe('GET');
  req.flush(mockResponse);
});



it('should return countries when ownerChange is triggered', () => {
  const mockResponse = [
    { code: 'ES', name: 'Spain' },
    { code: 'FR', name: 'France' }
  ];

  authMockService.getCountriesFilters = jasmine.createSpy()
    .and.returnValue(mockResponse);

  service.countries$.subscribe((countries) => {
    if (Array.isArray(countries)) {
      expect(countries.length).toBe(2);
      expect(countries[0].code).toBe('ES');
    } else {
      fail('Expected countries to be an array');
    }
  });

  service.onOwnerChange('owner456', false);
  const req = httpTestingController.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner456/Countries`);
  expect(req.request.method).toBe('GET');
  req.flush(mockResponse);
});
