import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { OrderDetailComponent } from './order-detail.component';
import { AuthService } from 'src/app/core/auth.service';
import { OrderService } from '../orders.service';
import { BreadcrumbService } from 'src/app/shared/breadcrumb/breadcrumbService';
import { IOrderViewModel } from './orderViewModel';
import { PolicyTypes } from 'src/app/core/common';
import { PageIdentifier } from 'src/app/enums/enumPagesIdentifiers';
import { RouterTestingModule } from '@angular/router/testing';

fdescribe('OrderDetailComponent', () => {
  let component: OrderDetailComponent;
  let fixture: ComponentFixture<OrderDetailComponent>;
  let router: Router;
  let mockOrderService: jasmine.SpyObj<OrderService>;
  let mockDialog: jasmine.SpyObj<MatDialog>;
  let mockAuthService: jasmine.SpyObj<AuthService>;
  let mockBreadcrumbService: jasmine.SpyObj<BreadcrumbService>;

  const orderDetailMock: IOrderViewModel = {
    id: 1,
    owner: 'testOwner',
    omegaId: 'omega123',
    mkOrderId: 'MK123',
    orderStatus: 'Pending'
  } as any;

  beforeEach(async () => {
    mockOrderService = jasmine.createSpyObj('OrderService', ['changeMKOrderId', 'orderDeliveryKmsChange', 'patchNewStatus']);
    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);
    mockAuthService = jasmine.createSpyObj('AuthService', ['authorize']);
    mockBreadcrumbService = jasmine.createSpyObj('BreadcrumbService', ['onGoBack', 'onNavigateTo']);

    await TestBed.configureTestingModule({
      declarations: [OrderDetailComponent],
      imports: [RouterTestingModule],
      providers: [
        DatePipe,
        { provide: OrderService, useValue: mockOrderService },
        { provide: MatDialog, useValue: mockDialog },
        { provide: AuthService, useValue: mockAuthService },
        { provide: BreadcrumbService, useValue: mockBreadcrumbService },
        {
          provide: ActivatedRoute,
          useValue: {
            data: of({
              orderDataResolver: {
                orderDetail: orderDetailMock
              }
            })
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(OrderDetailComponent);
    component = fixture.componentInstance;
    router = TestBed.inject(Router);
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should initialize orderDetail and newMkOrderId on ngOnInit', () => {
    expect(component.orderDetail).toEqual(orderDetailMock);
    expect(component.newMkOrderId).toBe(orderDetailMock.mkOrderId);
  });

  it('should return authorization result', () => {
    mockAuthService.authorize.and.returnValue(true);
    expect(component.authorize(PolicyTypes.Campaigns)).toBeTrue();
  });

  it('should navigate to order detail', () => {
    const spy = spyOn(router, 'navigate');
    component.navigateToOrderDetail(1, 'owner');
    expect(spy).toHaveBeenCalledWith(['/orders', 1, 'owner']);
  });

  it('should go back using breadcrumb', () => {
    component.onBack();
    expect(mockBreadcrumbService.onGoBack).toHaveBeenCalled();
  });

  it('should navigate to campaign detail using breadcrumb', () => {
    component.navigateToCampaignDetail('omega123', 'owner');
    expect(mockBreadcrumbService.onNavigateTo).toHaveBeenCalledWith(PageIdentifier.OrderDetail, ['campaigns', 'omega123', 'owner']);
  });

  it('should submit marketplace header id and call onSaveComplete', () => {
    component.orderDetail = orderDetailMock;
    component.newMkOrderId = 'MK456';
    mockOrderService.changeMKOrderId.and.returnValue(of(undefined));
    const spy = spyOn(component as any, 'onSaveComplete');

    component.onSubmitMarketplaceHeaderId();
    expect(component.orderDetail.mkOrderId).toBe('MK456');
    expect(spy).toHaveBeenCalled();
  });

  it('should submit km delivery and call onSaveComplete', () => {
    component.orderDetail = orderDetailMock;
    mockOrderService.orderDeliveryKmsChange.and.returnValue(of(undefined));
    const spy = spyOn(component as any, 'onSaveComplete');

    component.onSubmitKmDelivery();
    expect(spy).toHaveBeenCalledWith('Km at delivery updated');
  });

  it('should open modal and call changeStatus on close with result', () => {
    const mockDialogRef = { afterClosed: () => of({ newStatusType: 'Approved' }) };
    mockDialog.open.and.returnValue(mockDialogRef as any);
    const spy = spyOn(component as any, 'changeStatus');

    component.openModalChangeOrderStatus(orderDetailMock);
    expect(spy).toHaveBeenCalledWith({ newStatusType: 'Approved' });
  });

  it('should not change status if newStatusType is empty', () => {
    const dialogSpy = spyOn(component as any, 'openDialog');
    component.changeStatus({
      newStatusType: '',
      customerEmail: '',
      cancelationReason: '',
      kmatDelivery: '',
      defaultCountryUri: '',
      estimatedDeliveryDate: '',
      iban: '',
      contractId: '',
      numberPlate: '',
      vehicleReadinessDate: '',
      returnReason: '',
      returnOutcome: '',
      kmrunatReturnRequestDay: '',
      damageConditions: ''
    });
    expect(dialogSpy).toHaveBeenCalledWith('Cannot send empty status');
  });

  it('should patch new status if valid', () => {
    component.orderDetail = orderDetailMock;
    mockOrderService.patchNewStatus.and.returnValue(of(undefined));
    const dialogSpy = spyOn(component as any, 'openDialog');
    const saveSpy = spyOn(component as any, 'onSaveComplete');

    component.changeStatus({
      newStatusType: 'Confirmed',
      customerEmail: '',
      cancelationReason: '',
      kmatDelivery: '',
      defaultCountryUri: '',
      estimatedDeliveryDate: '',
      iban: '',
      contractId: '',
      numberPlate: '',
      vehicleReadinessDate: '',
      returnReason: '',
      returnOutcome: '',
      kmrunatReturnRequestDay: '',
      damageConditions: ''
    });
    expect(component.orderDetail.orderStatus).toBe('Confirmed');
    expect(dialogSpy).toHaveBeenCalledWith('Status updated');
    expect(saveSpy).toHaveBeenCalled();
  });

  it('should navigate to orders page on save complete', async () => {
    component.orderDetail = orderDetailMock;
    const spy1 = spyOn(router, 'navigateByUrl').and.returnValue(Promise.resolve(true));
    const spy2 = spyOn(router, 'navigate');

    await component.onSaveComplete('');
    expect(spy1).toHaveBeenCalledWith('/', { skipLocationChange: true });
    expect(spy2).toHaveBeenCalledWith(['/orders', 1, 'testOwner']);
  });

  it('should navigate to exchange reference', () => {
    component.orderDetail = orderDetailMock;
    const spy = spyOn(router, 'navigate');
    component.exchangeReference();
    expect(spy).toHaveBeenCalledWith(['/orders', 1, 'testOwner', 'exchange']);
  });

  it('should unsubscribe on destroy', () => {
    const mockSub = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    component.sub = component.sub2 = component.sub3 = component.sub4 = component.sub5 = component.sub6 = component.subPrevURL = component.queryParamsSub = mockSub;
    component.ngOnDestroy();
    expect(mockSub.unsubscribe).toHaveBeenCalledTimes(8);
  });
});
