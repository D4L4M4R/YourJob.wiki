import { of } from 'rxjs';
import { ActivatedRoute } from '@angular/router';

describe('ngOnInit behavior', () => {
  it('should call setPreviousUrl on navService and build tabs if executeQuery is true', () => {
    const navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);
    const mockOwnerData = { executeQuery: true };

    const routeMock = {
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

    const mockOrderService = {
      ordersSummary$: of([
        { orderStatus: 'VALIDATED', ordersCount: 5 },
        { orderStatus: 'DELIVERED', ordersCount: 3 }
      ]),
      criteriaChanged: jasmine.createSpy('criteriaChanged'),
      summaryCriteriaChanged: jasmine.createSpy('summaryCriteriaChanged')
    };

    TestBed.overrideProvider(ActivatedRoute, { useValue: routeMock });
    TestBed.overrideProvider(NavigatorService, { useValue: navServiceSpy });
    TestBed.overrideProvider(OrderService, { useValue: mockOrderService });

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
    expect(mockOrderService.summaryCriteriaChanged).toHaveBeenCalled();
  });

  it('should not call buildSummaryTabs if executeQuery is false', () => {
    const navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);
    const routeMock = {
      data: of({ isCancellations: true }),
      queryParamMap: of({ get: () => null })
    };

    const mockOrderService = {
      ordersSummary$: of([]),
      criteriaChanged: jasmine.createSpy('criteriaChanged'),
      summaryCriteriaChanged: jasmine.createSpy('summaryCriteriaChanged')
    };

    TestBed.overrideProvider(ActivatedRoute, { useValue: routeMock });
    TestBed.overrideProvider(NavigatorService, { useValue: navServiceSpy });
    TestBed.overrideProvider(OrderService, { useValue: mockOrderService });

    component['ownersService'] = {
      ownerComponentQueryParameterAction$: of({ executeQuery: false })
    } as any;

    component.ngOnInit();

    expect(navServiceSpy.setPreviousUrl).toHaveBeenCalled();
    expect(component.isOrdersCancellations).toBeTrue();
    expect(mockOrderService.summaryCriteriaChanged).not.toHaveBeenCalled();
  });
});
