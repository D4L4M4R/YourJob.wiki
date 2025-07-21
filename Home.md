Ahora a cubrir el 100% de este:

import { DatePipe } from '@angular/common';
import { Component, Input, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { PageEvent } from '@angular/material/paginator';
import { Sort } from '@angular/material/sort';
import { ActivatedRoute, Router } from '@angular/router';
import { Subject, Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { OrderStatus } from 'src/app/enums/enumOrderStatus';
import { OwnersService } from 'src/app/shared/owners/owners.service';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { OrdersCriteria, PaginatedOrder } from '../order';
import { OrderService } from '../orders.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { NavigatorService } from 'src/app/core/navigator.service';
import { CampaignDetailResolved } from 'src/app/campaignsSearcher/detail/CampaignDetailViewModel';
import { BreadcrumbService } from 'src/app/shared/breadcrumb/breadcrumbService';
import { PageIdentifier } from 'src/app/enums/enumPagesIdentifiers';

@Component({
  selector: 'order-list',
  templateUrl: 'orderList.component.html',
  standalone: false
})
export class OrderListComponent implements OnInit, OnDestroy {
  @Input() set formDirty(value:boolean | null)
  {
     if(value)
        this.orders = undefined;
  }
  @Input() isSummary: boolean = false;
  @Input() ordersCriteria: OrdersCriteria | undefined
  sub: Subscription|undefined;
  subOrders: Subscription|undefined;
  orders: PaginatedOrder | undefined;
  orderStatus = OrderStatus;
  parentSub: Subscription|undefined;
  private errorMessageSubject = new Subject<string>();

  constructor(public dialog: MatDialog, private orderSearcherService: OrderService,
    private route: ActivatedRoute, private router: Router, public datePipe: DatePipe, 
    private breadcrumbService: BreadcrumbService,
    private authService: AuthService, private ownersService: OwnersService, private navService : NavigatorService) {
    }

  ngOnInit() {   
    this.subOrders = this.orderSearcherService.orders$.subscribe(
      {
        next: (orders) => {
          this.orders = orders;
        },
        error: (error) => 
        {
          var errorMessage = (<EntityTrackerError>error).friendlyMessage ?? 'Some error';
          this.openDialog(errorMessage);
        }
      });
    this.parentSub = this.route!.parent!.data.subscribe(data => {
        if(data && data['campaignDataResolver'])  
        {
          let dataResolver:CampaignDetailResolved = data['campaignDataResolver'];
          let campaignDetail = dataResolver.campaignDetail;   
          if(campaignDetail)
          {
            if(!this.ordersCriteria)
            {
              this.ordersCriteria = new OrdersCriteria(campaignDetail.countryModelName,campaignDetail.countrySource);
              this.ordersCriteria.countryCampaignId = campaignDetail.campaignCountryId;
            }
            this.ordersCriteria.pageNumber = 0;
            this.ordersCriteria.pageSize = 10;
            this.performFilter();
          }    
        }      
      });
    
  }

  errorMessage$ = this.errorMessageSubject.asObservable();

  onPaginateChange(event: PageEvent) {
    if(!this.ordersCriteria)
    {
      this.ordersCriteria = new OrdersCriteria("ALL");
    } 
    this.ordersCriteria.pageNumber = event.pageIndex;
    this.ordersCriteria.pageSize = event.pageSize;    
    this.performFilter();
    
  }
  onSortData(sort: Sort) {
    if(this.ordersCriteria)
    {
      this.ordersCriteria.orderBy = sort.active;
      this.ordersCriteria.orderDirection = sort.direction;
    }
    this.performFilter()
  }
  private performFilter() {
    if(this.ordersCriteria)
    {
      this.orderSearcherService.criteriaChanged(this.ordersCriteria);
    } 
  }
  openDialog(message: string): void {
    this.dialog.open(SimpleDialogComponent, {
      data: message
    });
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();       
    if (this.subOrders)
      this.subOrders.unsubscribe();   
  }
  navigateToDetail(id:number, owner:string): void{
      // this.router.navigate(['/orders',id,owner],
      // {
      //     queryParams: { ...this.ordersCriteria }
      // })
      this.breadcrumbService.onNavigateTo(PageIdentifier.OrderList, ['/orders', id.toString() ,owner], this.ordersCriteria);
    }
}
