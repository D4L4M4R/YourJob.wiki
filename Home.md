it('should call stepCriteriaChanged with "2" on ngAfterViewInit', () => {
  mockService = jasmine.createSpyObj('OrderService', ['exchange', 'stepCriteriaChanged']);
  TestBed.overrideProvider(OrderService, { useValue: mockService });

  fixture = TestBed.createComponent(Step2OrderExchangeComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();

  component.ngAfterViewInit();

  expect(mockService.stepCriteriaChanged).toHaveBeenCalledWith("2");
});

it('should navigate to step1 if rightOrder is undefined', async () => {
  const router = TestBed.inject(Router);
  const navigateSpy = spyOn(router, 'navigate').and.stub();

  fixture = TestBed.createComponent(Step2OrderExchangeComponent);
  component = fixture.componentInstance;

  component['route'] = {
    snapshot: { queryParams: {} },
    parent: {
      data: of({
        resolvedData: {
          allOrderDataModel: {
            leftOrder: { id: 123, owner: 'OWNER' },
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
  const navigateSpy = spyOn(router, 'navigate').and.stub();

  const leftOrder = { id: 123, owner: 'OWNER' };
  const rightOrder = { mkOrderId: 'MKID', owner: 'OWNER' };

  component.allOrderDataModel = {
    leftOrder,
    rightOrder,
    result: undefined,
    error: undefined
  } as any;

  component.onClickBack();

  expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
  expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
});

import { throwError } from 'rxjs';

it('should navigate with queryParams on exchange error', () => {
  const router = TestBed.inject(Router);
  const navigateSpy = spyOn(router, 'navigate').and.stub();

  const errorResponse = new EntityTrackerError();
  errorResponse.friendlyMessage = "Some error";

  component.allOrderDataModel = {
    leftOrder: { id: 1, omegaId: 'omegaId', owner: 'OWNER' },
    rightOrder: { mkOrderId: 'MKID', owner: 'OWNER' }
  } as any;

  component.cancelOldOrder = false;
  component.newStatus = "DELIVERED";
  component.reason = "Out of stock";

  mockService.exchange.and.returnValue(throwError(() => errorResponse));

  component.exchange();

  expect(component.allOrderDataModel!.error).toBe("Some error");
  expect(component.allOrderDataModel!.result).toBeUndefined();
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
