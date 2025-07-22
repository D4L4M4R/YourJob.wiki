import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Step2OrderExchangeComponent } from './step2OrderExchange.component';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { OrderExchangeDTO } from '../order';

// Mocks comunes
const leftOrder = { id: 123, owner: 'OWNER', omegaId: 'omegaId' };
const rightOrder = { mkOrderId: 'MKID', owner: 'OWNER' };

let mockService: jasmine.SpyObj<OrderService>;
let mockNavigatorService: jasmine.SpyObj<NavigatorService>;

const createComponent = async (routeMock: any = null): Promise<ComponentFixture<Step2OrderExchangeComponent>> => {
  mockService = jasmine.createSpyObj('OrderService', ['exchange', 'stepCriteriaChanged']);
  mockNavigatorService = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

  await TestBed.configureTestingModule({
    declarations: [Step2OrderExchangeComponent],
    providers: [
      { provide: OrderService, useValue: mockService },
      { provide: NavigatorService, useValue: mockNavigatorService },
      { provide: ActivatedRoute, useValue: routeMock },
      { provide: Router, useValue: jasmine.createSpyObj('Router', ['navigate']) },
    ]
  }).compileComponents();

  const fixture = TestBed.createComponent(Step2OrderExchangeComponent);
  fixture.detectChanges();
  return fixture;
};

describe('Step2OrderExchangeComponent', () => {
  let fixture: ComponentFixture<Step2OrderExchangeComponent>;
  let component: Step2OrderExchangeComponent;
  let router: Router;

  describe('ngAfterViewInit', () => {
    it('should call stepCriteriaChanged with "2"', async () => {
      fixture = await createComponent({
        snapshot: { queryParams: {} },
        parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
      });
      component = fixture.componentInstance;
      component.ngAfterViewInit();
      expect(mockService.stepCriteriaChanged).toHaveBeenCalledWith("2");
    });
  });

  describe('onClickBack()', () => {
    it('should clear rightOrder and navigate to step1', async () => {
      fixture = await createComponent({
        snapshot: { queryParams: {} },
        parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
      });
      component = fixture.componentInstance;
      router = TestBed.inject(Router);
      const navigateSpy = spyOn(router, 'navigate');

      component.allOrderDataModel = {
        leftOrder,
        rightOrder,
        result: undefined,
        error: undefined
      };

      component.onClickBack();
      expect(component.allOrderDataModel!.rightOrder).toBeUndefined();
      expect(navigateSpy).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
    });
  });

  describe('ngOnInit()', () => {
    it('should navigate to step1 if rightOrder is undefined', async () => {
      const routeMock = {
        snapshot: { queryParams: {} },
        parent: {
          data: of({ resolvedData: { allOrderDataModel: { leftOrder, rightOrder: undefined } } })
        }
      };

      fixture = await createComponent(routeMock);
      router = TestBed.inject(Router);
      expect(router.navigate).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step1']);
    });
  });

  describe('exchange()', () => {
    it('should navigate to step3 on success', async () => {
      fixture = await createComponent({
        snapshot: { queryParams: {} },
        parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
      });
      component = fixture.componentInstance;
      router = TestBed.inject(Router);

      mockService.exchange.and.returnValue(of(null));

      component.allOrderDataModel = { leftOrder, rightOrder } as any;
      component.newStatus = 'DELIVERED';
      component.reason = 'Out of stock';
      component.cancelOldOrder = false;

      component.exchange();
      expect(router.navigate).toHaveBeenCalledWith(['/orders', 123, 'OWNER', 'exchange', 'step3']);
    });

    it('should navigate with queryParams on error', async () => {
      fixture = await createComponent({
        snapshot: { queryParams: {} },
        parent: { data: of({ resolvedData: { allOrderDataModel: {} } }) }
      });
      component = fixture.componentInstance;
      router = TestBed.inject(Router);

      const error = new EntityTrackerError();
      error.friendlyMessage = 'Some error';
      mockService.exchange.and.returnValue(throwError(() => error));

      component.allOrderDataModel = { leftOrder, rightOrder } as any;
      component.newStatus = 'DELIVERED';
      component.reason = 'Out of stock';
      component.cancelOldOrder = false;

      component.exchange();

      expect(component.allOrderDataModel?.error).toBe('Some error');
      expect(router.navigate).toHaveBeenCalledWith(
        ['/orders', 123, 'OWNER', 'exchange', 'step3'],
        {
          queryParams: {
            newStatus: 'DELIVERED',
            cancelOldOrder: false,
            reason: 'Out of stock'
          }
        }
      );
    });
  });
});
