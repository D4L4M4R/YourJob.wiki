import { ComponentFixture, TestBed } from '@angular/core/testing';
import { OrderExchangeComponent } from './orderExchange.component';
import { ActivatedRoute } from '@angular/router';
import { of, Subscription, Subject } from 'rxjs';
import { MatDialogModule } from '@angular/material/dialog';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { DatePipe } from '@angular/common';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';

describe('OrderExchangeComponent', () => {
  let component: OrderExchangeComponent;
  let fixture: ComponentFixture<OrderExchangeComponent>;
  let stepSubject: Subject<number>;

  const mockAllOrderDataModel = {
    leftOrder: { id: 1, owner: 'OWNER' },
    rightOrder: { id: 2, owner: 'OWNER' }
  };

  beforeEach(() => {
    stepSubject = new Subject<number>();

    const mockOrderService = jasmine.createSpyObj('OrderService', ['step$'], {
      step$: stepSubject.asObservable()
    });

    TestBed.configureTestingModule({
      declarations: [OrderExchangeComponent],
      providers: [
        { provide: OrderService, useValue: mockOrderService },
        { provide: NavigatorService, useValue: {} },
        {
          provide: ActivatedRoute,
          useValue: {
            data: of({ resolvedData: { allOrderDataModel: mockAllOrderDataModel } })
          }
        },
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

    fixture = TestBed.createComponent(OrderExchangeComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should initialize with resolved data and call SetStep with 1', () => {
    expect(component.allOrderDataModel).toEqual(mockAllOrderDataModel);
    expect(component.step1).toBe('active');
    expect(component.step2).toBe('finish');
    expect(component.step3).toBe('finish');
  });

  it('should update steps on SetStep(2)', () => {
    component.SetStep(2);
    expect(component.step1).toBe('finish');
    expect(component.step2).toBe('active');
    expect(component.step3).toBe('finish');
  });

  it('should update steps on SetStep(3)', () => {
    component.SetStep(3);
    expect(component.step1).toBe('finish');
    expect(component.step2).toBe('finish');
    expect(component.step3).toBe('active');
  });

  it('should reset steps on SetStep(0)', () => {
    component.SetStep(0);
    expect(component.step1).toBe('disabled');
    expect(component.step2).toBe('disabled');
    expect(component.step3).toBe('disabled');
  });

  it('should react to step$ changes', () => {
    stepSubject.next(2);
    expect(component.step1).toBe('finish');
    expect(component.step2).toBe('active');
    expect(component.step3).toBe('finish');

    stepSubject.next(3);
    expect(component.step1).toBe('finish');
    expect(component.step2).toBe('finish');
    expect(component.step3).toBe('active');
  });

  it('should unsubscribe on destroy', () => {
    component.sub = new Subscription();
    component.stepsSub = new Subscription();

    const spy1 = spyOn(component.sub, 'unsubscribe');
    const spy2 = spyOn(component.stepsSub, 'unsubscribe');

    component.ngOnDestroy();

    expect(spy1).toHaveBeenCalled();
    expect(spy2).toHaveBeenCalled();
  });
});
