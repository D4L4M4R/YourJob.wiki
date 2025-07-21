it('should call setPreviousUrl on navService and build tabs if executeQuery is true', () => {
  const mockOwnerData = { executeQuery: true };

  const activatedRouteMock = {
    data: of({ isCancellations: false }),
    queryParamMap: of({
      get: (key: string) => {
        const params: any = {
          orderId: 'ORD123',
          dates: '2023-01-01',
          status: 'VALIDATED',
          countryCampaignId: 'CC01',
          pageNumber: '2',
          pageSize: '20'
        };
        return params[key];
      }
    })
  };

  const navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

  TestBed.overrideProvider(ActivatedRoute, { useValue: activatedRouteMock });
  TestBed.overrideProvider(NavigatorService, { useValue: navServiceSpy });

  component['ownersService'] = {
    ownerComponentQueryParameterAction$: of(mockOwnerData)
  } as any;

  component.ngOnInit();

  expect(navServiceSpy.setPreviousUrl).toHaveBeenCalledWith(location.pathname);
  expect(component.isOrdersCancellations).toBeFalse();
  expect(component.filterOrderId).toBe('ORD123');
  expect(component.dates).toBe('2023-01-01');
  expect(component.currentStatus).toBe('VALIDATED');
  expect(component.filterCountryCampaignId).toBe('CC01');
  expect(component.pageIndex).toBe(2);
  expect(component.size).toBe(20);
  expect(mockService.summaryCriteriaChanged).toHaveBeenCalled();
});
