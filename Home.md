Ahora necesito cubrir el 80% de este:

import { Component, OnDestroy, OnInit } from "@angular/core";
import { ActivatedRoute, Params, Router } from "@angular/router";
import { Subscription } from "rxjs";
import { MatDialog } from "@angular/material/dialog";
import { PolicyTypes } from "src/app/core/common";
import { AuthService } from "src/app/core/auth.service";
import { CampaignStatusTypes as OrderStatusTypes } from "src/app/enums/enumCampaignStatusTypes";
import { FormControl, FormGroup } from "@angular/forms";
import { DatePipe } from "@angular/common";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import { OrderService } from "../orders.service";
import { IOrderViewModel, OrderDetailResolved } from "./orderViewModel";
import { ChangeOrderStatusComponent } from "./changeStatus/change-order-status.component";
import { OrderStatusData } from "./changeStatus/changeOrderStatusData";
import { ComponentBase } from "src/app/core/componentBase";
import { BreadcrumbService } from "src/app/shared/breadcrumb/breadcrumbService";
import { PageIdentifier } from 'src/app/enums/enumPagesIdentifiers';

@Component(
    {
        templateUrl: './order-detail.component.html',
        styleUrls: ["./../../../tabs.css"]
    }
)

export class OrderDetailComponent extends ComponentBase implements OnInit, OnDestroy {
    orderDetail: IOrderViewModel | undefined;
    sub: Subscription | undefined;
    sub2: Subscription | undefined;
    sub3: Subscription | undefined;
    sub4: Subscription | undefined;
    sub5: Subscription | undefined;
    sub6: Subscription | undefined;
    subPrevURL: Subscription | undefined;
    queryParamsSub: Subscription | undefined;
    errorMessage = '';
    policyTypesEnum = PolicyTypes;
    dueDateForm = new FormGroup({
        DueDate: new FormControl()
    });
    queryParams!: Params;
    orderStatusTypes = Object.values(OrderStatusTypes).filter((f) => isNaN(Number(f)));
    newOrderStatusType: string = '';
    newMkOrderId: string = '';
    
    constructor(private route: ActivatedRoute,
        private router: Router,
        private orderService: OrderService,
        dialog: MatDialog,
        private authService: AuthService,
        datePipe: DatePipe,
        private breadcrumbService: BreadcrumbService) {

        super(dialog);
    }

    ngOnInit(): void {
        this.sub2 = this.route.data.subscribe(
            data => {
                const orderDetailResolved: OrderDetailResolved = data['orderDataResolver'];
                if (orderDetailResolved.error) {
                    this.openDialog(orderDetailResolved.error);
                    this.onBack();
                }
                if (orderDetailResolved.orderDetail) {
                    this.orderDetail = orderDetailResolved.orderDetail;
                    this.newMkOrderId = orderDetailResolved.orderDetail.mkOrderId;
                }
            }
        );
    }

    authorize(policy: PolicyTypes): boolean {
        return this.authService.authorize(policy);
    }

    navigateToOrderDetail(id: number, owner: string): void {
        this.router.navigate(['/orders', id, owner]);
    }

    onBack(): void {
        this.breadcrumbService.onGoBack();
    }

    navigateToCampaignDetail(omegaId: string, owner: string): void {
        this.breadcrumbService.onNavigateTo(PageIdentifier.OrderDetail, ["campaigns", omegaId, owner]);
    }

    onSubmitMarketplaceHeaderId(): void {
        this.sub3 = this.orderService.changeMKOrderId(this.orderDetail?.owner ?? '', this.orderDetail?.id ?? 0, this.orderDetail?.omegaId ?? '', this.newMkOrderId ?? '').subscribe(
            {
                next: (data: void | EntityTrackerError) => {
                    this.orderDetail!.mkOrderId = this.newMkOrderId;
                    this.onSaveComplete("Marketplace id updated")
                },
                error: (error: EntityTrackerError) => this.onSaveError(error)
            }
        );
    }
    onSubmitKmDelivery(): void {
        this.sub4 = this.orderService.orderDeliveryKmsChange(this.orderDetail!).subscribe(
            {
                next: (data: void | EntityTrackerError) => this.onSaveComplete("Km at delivery updated"),
                error: (error: EntityTrackerError) => this.onSaveError(error)
            }
        );
    }
    openModalChangeOrderStatus(item: IOrderViewModel) {

        let dialogRef = this.dialog.open(ChangeOrderStatusComponent, {
            data: item
        });

        this.sub5 = dialogRef.afterClosed().subscribe(result => {
            if (result != undefined)
                this.changeStatus(result)
        });
    }
    changeStatus(data: OrderStatusData) {
      if(data.newStatusType==""){
        this.openDialog("Cannot send empty status");
        return;
      }
      this.sub6 = this.orderService.patchNewStatus(this.orderDetail?.omegaId!, data).subscribe(
        {
            next: () => {
                this.orderDetail!.orderStatus = data.newStatusType;
                this.openDialog("Status updated");
                this.onSaveComplete("");
            },
            error: (error: EntityTrackerError) => this.onSaveError(error)
        }
    );
  }


    onSaveComplete(data: string) {
        this.router.navigateByUrl('/', { skipLocationChange: true }).then(() => {
            this.router.navigate(['/orders', this.orderDetail!.id, this.orderDetail!.owner]);
        });
    }

    exchangeReference() {
        this.router.navigate(['/orders', this.orderDetail!.id, this.orderDetail!.owner, 'exchange']);
    }

    ngOnDestroy(): void {
        if (this.sub !== undefined)
            this.sub.unsubscribe();
        if (this.sub2 !== undefined)
            this.sub2.unsubscribe();
        if (this.sub3 !== undefined)
            this.sub3.unsubscribe();
        if (this.sub4 !== undefined)
            this.sub4.unsubscribe();
        if (this.sub5 !== undefined)
            this.sub5.unsubscribe();
        if (this.sub6 !== undefined)
            this.sub6.unsubscribe();
        if (this.queryParamsSub !== undefined)
            this.queryParamsSub.unsubscribe();
        if (this.subPrevURL !== undefined)
            this.subPrevURL.unsubscribe();

    }
}


Tengo esto:


import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { OrderDetailComponent } from './order-detail.component';

describe('OrderDetailComponent', () => {
  let component: OrderDetailComponent;
  let fixture: ComponentFixture<OrderDetailComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ OrderDetailComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            data: of({ resolvedData: { campaignDetail: {}, error: null } })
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
        provideHttpClientTesting(),       
      ]
    })
    .compileComponents();

    fixture = TestBed.createComponent(OrderDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
