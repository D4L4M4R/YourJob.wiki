import { ComponentFixture, TestBed } from '@angular/core/testing';
import { OrderListComponent } from './orderList.component';
import { OrderService } from '../orders.service';
import { of, throwError } from 'rxjs';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialogModule } from '@angular/material/dialog';
import { DatePipe } from '@angular/common';
import { OrdersCriteria, PaginatedOrder } from '../order';
import { CampaignDetailResolved } from 'src/app/campaignsSearcher/detail/CampaignDetailViewModel';
import { MatPaginatorModule, PageEvent } from '@angular/material/paginator';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { BreadcrumbService } from 'src/app/shared/breadcrumb/breadcrumbService';

describe('OrderListComponent', () => {
  let component: OrderListComponent;
  let fixture: ComponentFixture<OrderListComponent>;
  let orderServiceSpy: jasmine.SpyObj<OrderService>;
  let breadcrumbServiceSpy: jasmine.SpyObj<BreadcrumbService>;

  const mockOrders: PaginatedOrder = {
    data: [],
    totalCount: 5
  };

  beforeEach(async () => {
    const routeMock = {
      parent: {
        data: of({
          campaignDataResolver: {
            campaignDetail: {
              countryModelName: 'ES',
              countrySource: 'ES',
              campaignCountryId: 'CAMP01'
            }
          } as CampaignDetailResolved
        })
      }
    };

    orderServiceSpy = jasmine.createSpyObj('OrderService', ['criteriaChanged'], { orders$: of(mockOrders) });
    breadcrumbServiceSpy = jasmine.createSpyObj('BreadcrumbService', ['onNavigateTo']);

    await TestBed.configureTestingModule({
      declarations: [OrderListComponent],
      imports: [MatDialogModule, MatPaginatorModule, BrowserAnimationsModule],
      providers: [
        { provide: OrderService, useValue: orderServiceSpy },
        { provide: ActivatedRoute, useValue: routeMock },
        { provide: Router, useValue: {} },
        { provide: DatePipe, useValue: new DatePipe('en-US') },
        { provide: BreadcrumbService, useValue: breadcrumbServiceSpy }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(OrderListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load orders from the service on init', () => {
    expect(component.orders).toEqual(mockOrders);
  });

  it('should initialize ordersCriteria from campaignDetail on init', () => {
    expect(component.ordersCriteria).toBeTruthy();
    expect(component.ordersCriteria?.countryCode).toBe('ES');
    expect(component.ordersCriteria?.countryCampaignId).toBe('CAMP01');
    expect(orderServiceSpy.criteriaChanged).toHaveBeenCalled();
  });

  it('should call performFilter and update pagination on onPaginateChange', () => {
    const event: PageEvent = { pageIndex: 2, pageSize: 20, length: 100 };
    component.ordersCriteria = new OrdersCriteria('ES');
    component.onPaginateChange(event);
    expect(component.ordersCriteria.pageNumber).toBe(2);
    expect(component.ordersCriteria.pageSize).toBe(20);
    expect(orderServiceSpy.criteriaChanged).toHaveBeenCalled();
  });

  it('should update orderBy and direction on sort', () => {
    component.ordersCriteria = new OrdersCriteria('ES');
    component.onSortData({ active: 'orderId', direction: 'desc' });
    expect(component.ordersCriteria.orderBy).toBe('orderId');
    expect(component.ordersCriteria.orderDirection).toBe('desc');
    expect(orderServiceSpy.criteriaChanged).toHaveBeenCalled();
  });

  it('should open dialog on error from orders$', () => {
    const errorService = jasmine.createSpyObj('OrderService', [], { orders$: throwError(() => ({ friendlyMessage: 'Error!' })) });
    TestBed.overrideProvider(OrderService, { useValue: errorService });
    const errorFixture = TestBed.createComponent(OrderListComponent);
    const errorComponent = errorFixture.componentInstance;
    spyOn(errorComponent, 'openDialog');
    errorFixture.detectChanges();
    expect(errorComponent.openDialog).toHaveBeenCalledWith('Error!');
  });

  it('should unsubscribe on destroy', () => {
    component.subOrders = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    component.parentSub = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    component.ngOnDestroy();
    expect(component.subOrders.unsubscribe).toHaveBeenCalled();
    expect(component.parentSub.unsubscribe).toHaveBeenCalled();
  });

  it('should clear orders when formDirty is set to true', () => {
    component.orders = { data: [], totalCount: 2 };
    component.formDirty = true;
    expect(component.orders).toBeUndefined();
  });

  it('should call breadcrumb navigation on navigateToDetail', () => {
    component.ordersCriteria = new OrdersCriteria('ES');
    component.navigateToDetail(1, 'OWNER');
    expect(breadcrumbServiceSpy.onNavigateTo).toHaveBeenCalled();
  });
});
