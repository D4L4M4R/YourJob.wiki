Este test:

  it('should get marketplace delegations', () => {
    const mockDelegations = [{ marketplaceCode: 'AMZ', delegated: true }];
    service.getMarketplaceDelegations().subscribe(data => {
      expect(data).toEqual(mockDelegations);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}MarketplaceDelegations`);
    expect(req.request.method).toBe('GET');
    req.flush(mockDelegations);
  });

En 

expect(data).toEqual(mockDelegations);

Me da este error:

Argument of type '{ marketplaceCode: string; delegated: boolean; }[]' is not assignable to parameter of type 'Expected<ArrayLike<IMarketplaceDelegation>> | ArrayContaining<IMarketplaceDelegation>'.
  Type '{ marketplaceCode: string; delegated: boolean; }[]' is not assignable to type '{ [x: number]: ExpectedRecursive<IMarketplaceDelegation>; length: ExpectedRecursive<number>; }'.
    'number' index signatures are incompatible.
      Type '{ marketplaceCode: string; delegated: boolean; }' is not assignable to type 'ExpectedRecursive<IMarketplaceDelegation>'.ts(2345)