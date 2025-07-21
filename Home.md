import { ComponentFixture, TestBed } from '@angular/core/testing';
import { OrderListComponent } from './orderList.component';
import { OrderService } from '../orders.service';
import { of, throwError } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { DatePipe } from '@angular/common';
import { OrderStatus } from 'src/app/enums/enumOrderStatus';
import { OrdersCriteria } from '../order';
import { PaginatedOrder } from '../order';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { NavigatorService } from 'src/app/core/navigator.service';
import { BreadcrumbService } from 'src/app/shared/breadcrumb/breadcrumbService';

describe('OrderListComponent', () => {
  let component: OrderListComponent;
  let fixture: ComponentFixture<OrderListComponent>;
  let orderServiceSpy: any;
  let dialogSpy: any;
  let breadcrumbSpy: any;

  const ordersMock: PaginatedOrder = {
    results: [{ id: 1, owner: 'owner1' } as any],
    currentPage: 1,
    pageCount: 1,
    pageSize: 10,
    rowCount: 1,
    linkTemplate: null,
    firstRowOnPage: 1,
    lastRowOnPage: 1,
    sort: null
  };

  beforeEach(async () => {
    orderServiceSpy = jasmine.createSpyObj('OrderService', ['criteriaChanged'], {
      orders$: of(ordersMock)
    });
    dialogSpy = jasmine.createSpyObj('MatDialog', ['open']);
    breadcrumbSpy = jasmine.createSpyObj('BreadcrumbService', ['onNavigateTo']);

    await TestBed.configureTestingModule({
      declarations: [OrderListComponent],
      providers: [
        { provide: OrderService, useValue: orderServiceSpy },
        { provide: MatDialog, useValue: dialogSpy },
        { provide: ActivatedRoute, useValue: { parent: { data: of({ campaignDataResolver: { campaignDetail: { countryModelName: 'ES', countrySource: 'ES', campaignCountryId: 'CC01' } } }) } } },
        { provide: Router, useValue: {} },
        { provide: NavigatorService, useValue: {} },
        { provide: DatePipe, useClass: DatePipe },
        { provide: BreadcrumbService, useValue: breadcrumbSpy }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(OrderListComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load orders and build criteria from campaign on init', () => {
    component.ngOnInit();
    expect(component.orders?.results.length).toBe(1);
    expect(component.ordersCriteria?.countryId).toBe('ES');
    expect(component.ordersCriteria?.countryCampaignId).toBe('CC01');
    expect(orderServiceSpy.criteriaChanged).toHaveBeenCalled();
  });

  it('should handle errors and open dialog', () => {
    orderServiceSpy.orders$ = throwError(() => ({ friendlyMessage: 'Error message' } as EntityTrackerError));
    component.ngOnInit();
    expect(dialogSpy.open).toHaveBeenCalled();
  });

  it('should update pagination and call performFilter', () => {
    component.ordersCriteria = new OrdersCriteria('owner', 'ES');
    const spy = spyOn<any>(component, 'performFilter');
    component.onPaginateChange({ pageIndex: 2, pageSize: 20 } as any);
    expect(component.ordersCriteria.pageNumber).toBe(2);
    expect(component.ordersCriteria.pageSize).toBe(20);
    expect(spy).toHaveBeenCalled();
  });

  it('should update sort and call performFilter', () => {
    component.ordersCriteria = new OrdersCriteria('owner', 'ES');
    const spy = spyOn<any>(component, 'performFilter');
    component.onSortData({ active: 'orderId', direction: 'asc' });
    expect(component.ordersCriteria.orderBy).toBe('orderId');
    expect(component.ordersCriteria.orderDirection).toBe('asc');
    expect(spy).toHaveBeenCalled();
  });

  it('should emit correct dialog on openDialog', () => {
    component.openDialog('Some error');
    expect(dialogSpy.open).toHaveBeenCalledWith(SimpleDialogComponent, { data: 'Some error' });
  });

  it('should call breadcrumbService.onNavigateTo on navigateToDetail', () => {
    component.ordersCriteria = new OrdersCriteria('owner', 'ES');
    component.navigateToDetail(123, 'ES');
    expect(breadcrumbSpy.onNavigateTo).toHaveBeenCalledWith(jasmine.anything(), ['/orders', '123', 'ES'], component.ordersCriteria);
  });

  it('should clear orders when formDirty is set to true', () => {
    component.orders = ordersMock;
    component.formDirty = true;
    expect(component.orders).toBeUndefined();
  });
});
