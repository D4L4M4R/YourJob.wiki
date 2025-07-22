Y lo mismo con este:

import { DatePipe } from '@angular/common';
import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { AllOrderDataModel } from '../order';
import { OrderService } from '../orders.service';
import { NavigatorService } from 'src/app/core/navigator.service';

@Component({
  selector: 'orderExchange',
  templateUrl: 'orderExchange.component.html',
  styleUrls: ["./../../../tabs.css"]
})
export class OrderExchangeComponent implements OnInit, OnDestroy {

  sub: Subscription | undefined;
  stepsSub: Subscription | undefined;

  allOrderDataModel: AllOrderDataModel | undefined;

  step1: string = "disabled";
  step2: string = "disabled";
  step3: string = "disabled";

  constructor(public dialog: MatDialog, private orderSearcherService: OrderService,
    private route: ActivatedRoute, private router: Router, public datePipe: DatePipe,
    private authService: AuthService, private orderService: OrderService, private navService: NavigatorService) {
  }

  ngOnInit() {
    this.sub = this.route.data.subscribe(data => {
      this.allOrderDataModel = data['resolvedData'].allOrderDataModel;
    });

    this.SetStep(1);

    this.stepsSub = this.orderService.step$.subscribe(
      {
        next: (step) => {
          this.SetStep(+step);
        },
        error: (error) => console.log(error)
      });
  }

  SetStep(page: number) {
    switch (page) {
      case 1:
        this.step1 = "active";
        this.step2 = "finish";
        this.step3 = "finish";
        break;
      case 2:
        this.step1 = "finish";
        this.step2 = "active";
        this.step3 = "finish";
        break;
      case 3:
        this.step1 = "finish";
        this.step2 = "finish";
        this.step3 = "active";
        break;
      default:
        this.step1 = "disabled";
        this.step2 = "disabled";
        this.step3 = "disabled";
        break;
    }
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.stepsSub)
      this.stepsSub.unsubscribe();
  }
}