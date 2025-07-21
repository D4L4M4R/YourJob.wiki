import { ComponentFixture, TestBed } from '@angular/core/testing';
import { OrderSearcherComponent } from './orderSearcher.component';
import { ActivatedRoute, Router } from '@angular/router';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { NgForm, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { AuthService } from '../../core/auth.service';
import { OwnersService } from '../../shared/owners/owners.service';
import { PricingListService } from '../../shared/pricingList/pricingList.service';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { PolicyTypes } from '../../core/common';

describe('OrderSearcherComponent', () => {
  let component: OrderSearcherComponent;
  let fixture: ComponentFixture<OrderSearcherComponent>;

  let ownersServiceMock: any;
  let routerMock: any;
  let authServiceMock: any;
  let orderServiceMock: any;
  let navigatorMock: any;

  beforeEach(async () => {
    ownersServiceMock = {
      ownerComponentQueryParameterAction$: of({ executeQuery: true })
    };
    routerMock = jasmine.createSpyObj('Router', ['navigate']);
    authServiceMock = jasmine.createSpyObj('AuthService', ['authorize']);
    orderServiceMock = jasmine.createSpyObj('OrderService', ['criteriaChanged']);
    navigatorMock = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

    await TestBed.configureTestingModule({
      declarations: [OrderSearcherComponent],
      imports: [FormsModule, ReactiveFormsModule],
      providers: [
        { provide: ActivatedRoute, useValue: { queryParamMap: of(new Map<string, string>().set('orderId', '123')) } },
        { provide: MatDialog, useValue: {} },
        { provide: OwnersService, useValue: ownersServiceMock },
        { provide: Router, useValue: routerMock },
        { provide: AuthService, useValue: authServiceMock },
        { provide: OrderService, useValue: orderServiceMock },
        { provide: PricingListService, useValue: {} },
        { provide: NavigatorService, useValue: navigatorMock },
        DatePipe
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(OrderSearcherComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create the component', () => {
    expect(component).toBeTruthy();
  });

  it('should call setPreviousUrl and perform filter on init if executeQuery is true', () => {
    component.ngOnInit();
    expect(navigatorMock.setPreviousUrl).toHaveBeenCalled();
    expect(orderServiceMock.criteriaChanged).toHaveBeenCalled();
  });

  it('should reset paginator and mark form as pristine', () => {
    component.form = { form: jasmine.createSpyObj('NgForm', ['markAsPristine']) } as any;
    component.resetPaginator();
    expect(component.pageIndex).toBe(0);
    expect(component.form?.form.markAsPristine).toHaveBeenCalled();
  });

  it('should authorize using auth service', () => {
    authServiceMock.authorize.and.returnValue(true);
    const result = component.authorize(PolicyTypes.OrderView);
    expect(result).toBeTrue();
    expect(authServiceMock.authorize).toHaveBeenCalledWith(PolicyTypes.OrderView);
  });

  it('should update owner data and mark form as dirty if changed', () => {
    component.form = { form: jasmine.createSpyObj('NgForm', ['markAsDirty']) } as any;
    component.ownerId = 'OLD';
    component.countryId = 'OLD';
    component.marketplaceId = 'OLD';

    component.onOwnersChanged({ ownerId: 'NEW', countryId: 'NEW', marketplaceId: 'NEW', setDirty: true });

    expect(component.ownerId).toBe('NEW');
    expect(component.form?.form.markAsDirty).toHaveBeenCalled();
  });

  it('should clear purchase date and mark form as dirty', () => {
    const event = new Event('click');
    spyOn(event, 'stopPropagation');
    component.form = { form: jasmine.createSpyObj('NgForm', ['markAsDirty']) } as any;

    component.clearPurchaseDate(event);
    expect(event.stopPropagation).toHaveBeenCalled();
    expect(component.purchaseRange.get('start')?.value).toBeNull();
    expect(component.form?.form.markAsDirty).toHaveBeenCalled();
  });

  it('should clear last update date and mark form as dirty', () => {
    const event = new Event('click');
    spyOn(event, 'stopPropagation');
    component.form = { form: jasmine.createSpyObj('NgForm', ['markAsDirty']) } as any;

    component.clearLastUpdateDate(event);
    expect(event.stopPropagation).toHaveBeenCalled();
    expect(component.lastUpdateRange.get('start')?.value).toBeNull();
    expect(component.form?.form.markAsDirty).toHaveBeenCalled();
  });

  it('should mark form as dirty on change', () => {
    component.form = { form: jasmine.createSpyObj('NgForm', ['markAsDirty']) } as any;
    component.onChange({});
    expect(component.form?.form.markAsDirty).toHaveBeenCalled();
  });

  it('should build OrdersCriteria and call criteriaChanged in performFilter', () => {
    component.ownerId = 'owner';
    component.countryId = 'country';
    component.marketplaceId = 'market';
    component.haveInsuranceReference = true;
    component.havePlateNumber = true;
    (component as any).performFilter();
    expect(orderServiceMock.criteriaChanged).toHaveBeenCalled();
    expect(component.orderCriteria?.ownerId).toBe('owner');
  });

});
