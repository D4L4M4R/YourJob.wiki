import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Step1OrderExchangeComponent } from './step1OrderExchange.component';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of, Subscription, Subject } from 'rxjs';
import { DatePipe } from '@angular/common';
import { MatDialogModule } from '@angular/material/dialog';
import { MsalService, MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { Order, AllOrderDataModel } from '../order';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';

describe('Step1OrderExchangeComponent', () => {
  let component: Step1OrderExchangeComponent;
  let fixture: ComponentFixture<Step1OrderExchangeComponent>;
  let mockOrderService: any;
  let mockRouter: any;
  let subject: Subject<any>;

  const leftOrder: Order = { id: 1, owner: 'OWNER', mkOrderId: 'REF1', campaignInfo: { campaignOmegaId: 'CAMP' } } as any;
  const rightOrder: Order = { mkOrderId: 'REF2', owner: 'OWNER' } as any;
  const errorResponse = new EntityTrackerError();
  errorResponse.friendlyMessage = 'Reference not found';

  beforeEach(() => {
    subject = new Subject();
    mockOrderService = jasmine.createSpyObj('OrderService', ['stepCriteriaChanged', 'exchangeSecondSearchCriteriaChanged'], { exchangeSecondSearch$: subject });
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);

    const mockRoute = {
      parent: {
        data: of({ resolvedData: { allOrderDataModel: { leftOrder, rightOrder } } })
      }
    };

    TestBed.configureTestingModule({
      declarations: [Step1OrderExchangeComponent],
      providers: [
        { provide: OrderService, useValue: mockOrderService },
        { provide: ActivatedRoute, useValue: mockRoute },
        { provide: Router, useValue: mockRouter },
        { provide: NavigatorService, useValue: {} },
        MsalService,
        DatePipe,
        { provide: MSAL_INSTANCE, useFactory: MSALInstanceFactory },
        { provide: MSAL_GUARD_CONFIG, useFactory: MSALGuardConfigFactory },
        { provide: MSAL_INTERCEPTOR_CONFIG, useFactory: MSALInterceptorConfigFactory },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting()
      ],
      imports: [MatDialogModule]
    }).compileComponents();

    fixture = TestBed.createComponent(Step1OrderExchangeComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should initialize and subscribe', () => {
    expect(component.allOrderDataModel).toBeDefined();
    expect(component.allOrderDataModel?.leftOrder?.id).toBe(1);
  });

  it('should call stepCriteriaChanged on ngAfterViewInit', () => {
    component.ngAfterViewInit();
    jasmine.clock().install();
    jasmine.clock().tick(1);
    expect(mockOrderService.stepCriteriaChanged).toHaveBeenCalledWith('1');
    jasmine.clock().uninstall();
  });

  it('should trigger search with different reference', () => {
    component.newReference = 'REF2';
    component.allOrderDataModel = { leftOrder } as any;

    component.search();
    expect(mockOrderService.exchangeSecondSearchCriteriaChanged).toHaveBeenCalled();
  });

  it('should not search if reference is the same', () => {
    component.newReference = 'REF1';
    component.allOrderDataModel = { leftOrder } as any;

    component.search();
    expect(component.error).toContain('must be different');
    expect(mockOrderService.exchangeSecondSearchCriteriaChanged).not.toHaveBeenCalled();
  });

  it('should navigate to step2 on success', () => {
    component.allOrderDataModel = { leftOrder } as any;
    component.newReference = 'REF2';

    subject.next(rightOrder);

    expect(component.allOrderDataModel?.rightOrder).toBe(rightOrder);
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/orders', 1, 'OWNER', 'exchange', 'step2']);
  });

  it('should handle error response from search', () => {
    component.newReference = 'XYZ';
    subject.next(errorResponse);
    expect(component.error).toContain('The reference XYZ doesn\'t exist');
  });

  it('should unsubscribe on destroy', () => {
    component.sub = new Subscription();
    component.searchSub = new Subscription();

    const unsub1 = spyOn(component.sub, 'unsubscribe');
    const unsub2 = spyOn(component.searchSub, 'unsubscribe');

    component.ngOnDestroy();

    expect(unsub1).toHaveBeenCalled();
    expect(unsub2).toHaveBeenCalled();
  });
});
