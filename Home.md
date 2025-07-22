Ahora necesito cubrir el 80% de este:

import { DatePipe } from '@angular/common';
import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { EnumOrderStatus } from 'src/app/enums/enumOrderStatus';
import { AllOrderDataModel, OrderExchangeDTO } from '../order';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';

@Component({
  selector: 'orderExchangeStep2',
  templateUrl: 'step2OrderExchange.component.html',
  standalone: false
})
export class Step2OrderExchangeComponent implements OnInit, OnDestroy {

  sub: Subscription | undefined;
  exchangeSub: Subscription | undefined;

  allOrderDataModel: AllOrderDataModel | undefined;

  status = Object.keys(EnumOrderStatus).filter(key => isNaN(+key));

  newStatus: string | undefined;
  cancelOldOrder: boolean = false;
  reason: string | undefined;

  constructor(public dialog: MatDialog, private orderSearcherService: OrderService,
    private route: ActivatedRoute, private router: Router, public datePipe: DatePipe,
    private authService: AuthService, private orderService: OrderService, private navService: NavigatorService) {
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.orderService.stepCriteriaChanged("2");
    });
  }

  ngOnInit() {

    this.newStatus = this.route.snapshot.queryParams['newStatus'];
    this.cancelOldOrder = this.route.snapshot.queryParams['cancelOldOrder'];
    this.reason = this.route.snapshot.queryParams['reason'];

    this.sub = this.route.parent!.data.subscribe(data => {
      this.allOrderDataModel = data['resolvedData'].allOrderDataModel;
      if (this.allOrderDataModel?.rightOrder == undefined) {
        this.router.navigate(['/orders', this.allOrderDataModel!.leftOrder?.id, this.allOrderDataModel!.leftOrder?.owner, "exchange", "step1"])
      }
    });
  }

  onClickBack() {
    this.allOrderDataModel!.rightOrder = undefined;
    this.router.navigate(['/orders', this.allOrderDataModel!.leftOrder?.id, this.allOrderDataModel!.leftOrder?.owner, "exchange", "step1"])
  }

  exchange() {
    let orderExchangeDTO = new OrderExchangeDTO();
    orderExchangeDTO.cancelOrder = this.cancelOldOrder;
    orderExchangeDTO.omegaId = this.allOrderDataModel!.leftOrder?.omegaId;
    orderExchangeDTO.countrySource = this.allOrderDataModel!.rightOrder?.owner;
    orderExchangeDTO.marketplaceOrderId = this.allOrderDataModel!.rightOrder?.mkOrderId;
    orderExchangeDTO.status = this.newStatus;
    orderExchangeDTO.reason = this.reason;
    this.exchangeSub = this.orderService.exchange(orderExchangeDTO).subscribe(
      {
        next: () => {
          this.allOrderDataModel!.result = "Order changed correctly"
          this.allOrderDataModel!.error = undefined;
          this.router.navigate(['/orders', this.allOrderDataModel!.leftOrder?.id, this.allOrderDataModel!.leftOrder?.owner, "exchange", "step3"])
        },
        error: (error) => {
          this.allOrderDataModel!.error = error.friendlyMessage;
          this.allOrderDataModel!.result = undefined;
          this.router.navigate(['/orders', this.allOrderDataModel!.leftOrder?.id, this.allOrderDataModel!.leftOrder?.owner, "exchange", "step3"],
            {
              queryParams: {
                newStatus: this.newStatus,
                cancelOldOrder: this.cancelOldOrder,
                reason: this.reason
              }
            });
        }
      });
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.exchangeSub)
      this.exchangeSub.unsubscribe();
  }
}

Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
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
import { AllOrderDataModel, OrderExchangeDTO } from '../order';
import { Step2OrderExchangeComponent } from './step2OrderExchange.component';
import { of } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { NavigatorService } from 'src/app/core/navigator.service';
import { ActivatedRoute, RouterModule } from '@angular/router';

describe('Step2OrderExchangeComponent', () => {

  let allOrderDataModelError = new AllOrderDataModel();
  allOrderDataModelError!.error = "error";
  allOrderDataModelError!.result = undefined;

  let allOrderDataModelResult = new AllOrderDataModel();
  allOrderDataModelResult!.error = undefined;
  allOrderDataModelResult!.result = "result";

  let component: Step2OrderExchangeComponent;
  let fixture: ComponentFixture<Step2OrderExchangeComponent>;
  let mockedTypedService: OrderService;
  let mockNavigatorService: jasmine.SpyObj<NavigatorService>;
  let mockService;

  it('should ok', async () => {

    mockService = jasmine.createSpyObj('OrderService',['exchange']);
    
    mockNavigatorService = jasmine.createSpyObj('NavigatorService',['setPreviousUrl']);

    await TestBed.configureTestingModule({
    declarations: [Step2OrderExchangeComponent],
    imports: [MatDialogModule, FormsModule, ReactiveFormsModule, MatPaginatorModule, BrowserAnimationsModule, RouterModule,
        SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
        MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
    providers: [
        {
            provide: OrderService, useValue: mockService            
        },
        {
            provide: NavigatorService, useValue: mockNavigatorService
        },
        {
            provide: ActivatedRoute,
            useValue: {
                paramMap: of({ get: () => 'mockMarketplaceId' }),
                parent: {
                        data: of({ resolvedData: { campaignDetail: {}, error: null, allOrderDataModel: {leftOrder:{campaignInfo:{campaignName:null}}, result:'result'} } })
                    
                    },
                snapshot:{ 
                    queryParams:{newStatus:null,reason:null}
                }
            }
        },
        DatePipe,
        //NavigatorService,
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

    fixture = TestBed.createComponent(Step2OrderExchangeComponent);
    mockedTypedService = TestBed.inject(OrderService);
    component = fixture.componentInstance;
    fixture.detectChanges();

    let orderExchangeDTO = new OrderExchangeDTO();
    orderExchangeDTO.cancelOrder = false;
    orderExchangeDTO.omegaId = "omegaId";
    orderExchangeDTO.countrySource = "owner";
    orderExchangeDTO.marketplaceOrderId = "mkOrderId";
    orderExchangeDTO.status = "newStatus";
    orderExchangeDTO.reason = "reason";

    mockedTypedService!.exchange(orderExchangeDTO);

    expect(component.allOrderDataModel?.error).toBe(allOrderDataModelResult.error);
    expect(component.allOrderDataModel?.result).toBe(allOrderDataModelResult.result);
  });

  it('should fail', async () => {

     mockService = jasmine.createSpyObj('OrderService',['exchange']);
    
    mockNavigatorService = jasmine.createSpyObj('NavigatorService',['setPreviousUrl']);

    await TestBed.configureTestingModule({
    declarations: [Step2OrderExchangeComponent],
    imports: [MatDialogModule, FormsModule, ReactiveFormsModule, RouterTestingModule, MatPaginatorModule, BrowserAnimationsModule,
        SharedModule, ReactiveFormsModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatSelectModule, MatNativeDateModule, MatIconModule,
        MatSortModule, MatTabsModule, MatInputModule, MatAutocompleteModule, MatExpansionModule, MatFormFieldModule, MatDialogModule, MatCheckboxModule],
    providers: [
        {
            provide: OrderService, useValue: mockService
        },
        DatePipe,
        {
            provide: NavigatorService, useValue: mockNavigatorService
        },
        {
            provide: ActivatedRoute,
            useValue: {
                paramMap: of({ get: () => 'mockMarketplaceId' }),
                parent: {
                        data: of({ resolvedData: { campaignDetail: {}, error: null, allOrderDataModel: {leftOrder:{campaignInfo:{campaignName:null}}, error:'error'} } })
                    
                    },
                snapshot:{ 
                    queryParams:{newStatus:null,reason:null}
                }
            }
        },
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

    fixture = TestBed.createComponent(Step2OrderExchangeComponent);
    mockedTypedService = TestBed.inject(OrderService);
    component = fixture.componentInstance;
    fixture.detectChanges();

    let orderExchangeDTO = new OrderExchangeDTO();
    orderExchangeDTO.cancelOrder = false;
    orderExchangeDTO.omegaId = "omegaId";
    orderExchangeDTO.countrySource = "owner";
    orderExchangeDTO.marketplaceOrderId = "mkOrderId";
    orderExchangeDTO.status = "newStatus";
    orderExchangeDTO.reason = "reason";

    mockedTypedService!.exchange(orderExchangeDTO);

    expect(component.allOrderDataModel?.error).toBe(allOrderDataModelError.error);
    expect(component.allOrderDataModel?.result).toBe(allOrderDataModelError.result);
  });
});