it('should call stepCriteriaChanged with "2" on ngAfterViewInit', () => {
  const stepSpy = spyOn(mockService, 'stepCriteriaChanged');
  fixture = TestBed.createComponent(Step2OrderExchangeComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();

  component.ngAfterViewInit();
  expect(stepSpy).toHaveBeenCalledWith("2");
});

it('should navigate to step1 if rightOrder is undefined', () => {
  const router = TestBed.inject(Router);
  const navigateSpy = spyOn(router, 'navigate');
  const leftOrder = { id: 123, owner: 'OWNER' };

  component['route'] = {
    snapshot: { queryParams: {} },
    parent: {
      data: of({
        resolvedData: {
          allOrderDataModel: {
            leftOrder,
            rightOrder: undefined
          }
        }
      })
    }
  } as any;

  component.ngOnInit();

  expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
});

it('should clear rightOrder and navigate to step1 on onClickBack', () => {
  const router = TestBed.inject(Router);
  const navigateSpy = spyOn(router, 'navigate');
  const leftOrder = { id: 123, owner: 'OWNER' };
  const rightOrder = { mkOrderId: 'MKID', owner: 'OWNER' };

  component.allOrderDataModel = { leftOrder, rightOrder };
  component.onClickBack();

  expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
  expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
});

it('should navigate with queryParams on exchange error', () => {
  const router = TestBed.inject(Router);
  const navigateSpy = spyOn(router, 'navigate');

  const errorResponse = new EntityTrackerError();
  errorResponse.friendlyMessage = "Some error";

  component.allOrderDataModel = {
    leftOrder: { id: 1, omegaId: 'omegaId', owner: 'OWNER' },
    rightOrder: { mkOrderId: 'MKID', owner: 'OWNER' }
  } as any;

  component.cancelOldOrder = false;
  component.newStatus = "DELIVERED";
  component.reason = "Out of stock";

  mockService.exchange.and.returnValue(of(errorResponse).pipe(() => { throw errorResponse }));

  component.exchange();

  expect(navigateSpy).toHaveBeenCalledWith(
    ['/orders', 1, 'OWNER', 'exchange', 'step3'],
    {
      queryParams: {
        newStatus: 'DELIVERED',
        cancelOldOrder: false,
        reason: 'Out of stock'
      }
    }
  );
});
