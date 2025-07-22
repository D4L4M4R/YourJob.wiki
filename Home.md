Vale, necesito que me vuelvas a crear los test para cubrir el 80% de esto:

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