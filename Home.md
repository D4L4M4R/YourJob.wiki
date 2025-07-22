Ahora necesito cubrir el 80% de esto:

import { DatePipe } from '@angular/common';
import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { AllOrderDataModel, OrdersCriteria } from '../order';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ComponentBase } from 'src/app/core/componentBase';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';

@Component({
  selector: 'orderExchangeStep1',
  templateUrl: 'step1OrderExchange.component.html',
  standalone: false
})
export class Step1OrderExchangeComponent extends ComponentBase implements OnInit, OnDestroy {


  sub: Subscription | undefined;
  searchSub: Subscription | undefined;

  allOrderDataModel: AllOrderDataModel | undefined;

  newReference: string | undefined;
  error : string | undefined;
  constructor(dialog: MatDialog, private orderSearcherService: OrderService,
    private route: ActivatedRoute, private router: Router, public datePipe: DatePipe,
    private authService: AuthService, private orderService: OrderService, private navService: NavigatorService) {
    super(dialog)
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.orderService.stepCriteriaChanged("1");
    });
  }

  ngOnInit() {

    this.sub = this.route.parent!.data.subscribe(data => {
      this.allOrderDataModel = data['resolvedData'].allOrderDataModel;
    });

    
    this.searchSub = this.orderService.exchangeSecondSearch$.subscribe(
      {
        next: (response) => {

          if (response instanceof EntityTrackerError) {
            let error = `The reference ${this.newReference} doesn't exist for this campaign and marketplace. More details:`;
            this.error = error + (response.friendlyMessage??"Some error");
          }
          else {
            this.allOrderDataModel!.rightOrder = response;
            this.router.navigate(['/orders', this.allOrderDataModel!.leftOrder?.id, this.allOrderDataModel!.leftOrder?.owner, "exchange", "step2"])
          }
        }
      });
  }  

  search() {
   
    if(this.newReference===this.allOrderDataModel?.leftOrder?.mkOrderId)
    {
        this.error=`The reference ${this.newReference} must be different of the current one`;
        return;
    }

    let criteria = new OrdersCriteria();
    criteria.ownerId = this.allOrderDataModel?.leftOrder?.owner!;
    criteria.orderId = this.newReference!;
    criteria.campaignId = this.allOrderDataModel?.leftOrder?.campaignInfo?.campaignOmegaId!;
    
    this.orderService.exchangeSecondSearchCriteriaChanged(criteria);
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.searchSub)
      this.searchSub.unsubscribe();
  }
}

Tengo esto, por si sirve de algo:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { of } from 'rxjs';
import { MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG, MsalService } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { DatePipe } from '@angular/common';
import { MatPaginatorModule } from '@angular/material/paginator';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { SharedModule } from 'src/app/shared/shared.module';
import { MatTableModule } from '@angular/material/table';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatSelectModule } from '@angular/material/select';
import { MatNativeDateModule } from '@angular/material/core';
import { MatIconModule } from '@angular/material/icon';
import { MatSortModule } from '@angular/material/sort';
import { MatTabsModule } from '@angular/material/tabs';
import { MatInputModule } from '@angular/material/input';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatFormFieldModule } from '@angular/material/form-field';
import { OrderService } from '../orders.service';
import { AllOrderDataModel, Order, OrdersCriteria } from '../order';
import { Step1OrderExchangeComponent } from './step1OrderExchange.component';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute } from '@angular/router';

describe('Step1OrderExchangeComponent', () => {

  let allOrderDataModel = new AllOrderDataModel();
  allOrderDataModel!.leftOrder = new Order();
  allOrderDataModel!.leftOrder.accountName = "name";
  allOrderDataModel!.rightOrder = new Order();
  allOrderDataModel!.rightOrder.accountName = "name";

  let order: Order = new Order();
  order.accountName = "name";

  let component: Step1OrderExchangeComponent;
  let fixture: ComponentFixture<Step1OrderExchangeComponent>;
  let mockedTypedService: OrderService;
  let mockService;

  beforeEach(async () => {

    mockService = jasmine.createSpyObj(['exchangeSecondSearchCriteriaChanged']);
    mockService.exchangeSecondSearch$ = of(order);

    await TestBed.configureTestingModule({
    declarations: [Step1OrderExchangeComponent],
    imports: [MatDialogModule, FormsModule, ReactiveFormsModule, RouterTestingModule, MatPaginatorModule, BrowserAnimationsModule,
        SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
        MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
    providers: [
        {
            provide: OrderService, useValue: mockService
        },
        {
                provide: ActivatedRoute,
        
                useValue: {
                    paramMap: of({ get: () => 'mockMarketplaceId' }),
                    parent: {
                        data: of({ resolvedData: { allOrderDataModel: {leftOrder:{accountName:"name"},rightOrder:{accountName:"name"}}, error: null } })
                    }
                  }
              },
        DatePipe,
        NavigatorService,
        MsalService,
        {
            provide: MSAL_INSTANCE,
            useFactory: MSALInstanceFactory,
        },
        {
            provide: MSAL_GUARD_CONFIG,
            useFactory: MSALGuardConfigFactory,
        },
        {
            provide: MSAL_INTERCEPTOR_CONFIG,
            useFactory: MSALInterceptorConfigFactory,
        },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting()
    ]
})
      .compileComponents();

    fixture = TestBed.createComponent(Step1OrderExchangeComponent);
    mockedTypedService = TestBed.inject(OrderService);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should draw the items once the service is called', () => {
    let criteria: OrdersCriteria = new OrdersCriteria();
    criteria.ownerId = "ES";
    criteria.orderId = "orderId";
    criteria.campaignId = "campaignId";

    mockedTypedService!.exchangeSecondSearchCriteriaChanged(criteria);

    expect(component.allOrderDataModel?.leftOrder?.accountName).toBe(allOrderDataModel.leftOrder?.accountName);
    expect(component.allOrderDataModel?.rightOrder?.accountName).toBe(allOrderDataModel.rightOrder?.accountName);
  });
});