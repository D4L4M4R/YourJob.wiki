Pues con esto:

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

fdescribe('OrderDetailComponent', () => {
  let component: OrderDetailComponent;
  let fixture: ComponentFixture<OrderDetailComponent>;
  let mockRouter: jasmine.SpyObj<Router>;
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
    mockRouter = jasmine.createSpyObj('Router', ['navigate', 'navigateByUrl']);
    mockOrderService = jasmine.createSpyObj('OrderService', ['changeMKOrderId', 'orderDeliveryKmsChange', 'patchNewStatus']);
    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);
    mockAuthService = jasmine.createSpyObj('AuthService', ['authorize']);
    mockBreadcrumbService = jasmine.createSpyObj('BreadcrumbService', ['onGoBack', 'onNavigateTo']);

    await TestBed.configureTestingModule({
      declarations: [OrderDetailComponent],
      providers: [
        DatePipe,
        { provide: Router, useValue: mockRouter },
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
    component.navigateToOrderDetail(1, 'owner');
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/orders', 1, 'owner']);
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

  it('should navigate to orders page on save complete', () => {
    component.orderDetail = orderDetailMock;
    mockRouter.navigateByUrl.and.returnValue(Promise.resolve(true));
    component.onSaveComplete('');
    expect(mockRouter.navigateByUrl).toHaveBeenCalledWith('/', { skipLocationChange: true });
  });

  it('should navigate to exchange reference', () => {
    component.orderDetail = orderDetailMock;
    component.exchangeReference();
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/orders', 1, 'testOwner', 'exchange']);
  });

  it('should unsubscribe on destroy', () => {
    const mockSub = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    component.sub = component.sub2 = component.sub3 = component.sub4 = component.sub5 = component.sub6 = component.subPrevURL = component.queryParamsSub = mockSub;
    component.ngOnDestroy();
    expect(mockSub.unsubscribe).toHaveBeenCalledTimes(8);
  });
});


Me datodos estos errores:

[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should create](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20create)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should navigate to order detail](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20navigate%20to%20order%20detail)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should open modal and call changeStatus on close with result](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20open%20modal%20and%20call%20changeStatus%20on%20close%20with%20result)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should go back using breadcrumb](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20go%20back%20using%20breadcrumb)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should initialize orderDetail and newMkOrderId on ngOnInit](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20initialize%20orderDetail%20and%20newMkOrderId%20on%20ngOnInit)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should return authorization result](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20return%20authorization%20result)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should patch new status if valid](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20patch%20new%20status%20if%20valid)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should not change status if newStatusType is empty](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20not%20change%20status%20if%20newStatusType%20is%20empty)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should submit km delivery and call onSaveComplete](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20submit%20km%20delivery%20and%20call%20onSaveComplete)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should navigate to campaign detail using breadcrumb](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20navigate%20to%20campaign%20detail%20using%20breadcrumb)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should submit marketplace header id and call onSaveComplete](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20submit%20marketplace%20header%20id%20and%20call%20onSaveComplete)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should navigate to exchange reference](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20navigate%20to%20exchange%20reference)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should navigate to orders page on save complete](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20navigate%20to%20orders%20page%20on%20save%20complete)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)
[OrderDetailComponent](http://localhost:9876/context.html?spec=OrderDetailComponent) > [should unsubscribe on destroy](http://localhost:9876/context.html?spec=OrderDetailComponent%20should%20unsubscribe%20on%20destroy)
Error: NG0301: Export of name 'routerLinkActive' not found! Find more at https://angular.dev/errors/NG0301
error properties: Object({ code: -301 })
    at cacheMatchingLocalNames (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12931:23)
    at resolveDirectives (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12679:13)
    at elementStartFirstCreatePass (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24301:5)
    at ɵɵelementStart (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:24337:11)
    at templateFn (ng:///OrderDetailComponent.js:569:64)
    at executeTemplate (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:12159:9)
    at renderView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13366:13)
    at createAndRenderEmbeddedLView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:13436:9)
    at TemplateRef.createEmbeddedViewImpl (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:14389:31)
    at ViewContainerRef.createEmbeddedView (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/core.mjs:17109:37)