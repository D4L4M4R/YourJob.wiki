Ahora necesito cubrir el 80% de aquí:

import { Component, OnDestroy, ViewChild } from "@angular/core";
import { Subject, Subscription, switchMap } from "rxjs";
import { PageEvent } from '@angular/material/paginator';
import { DatePipe } from "@angular/common";
import { MatDialog } from "@angular/material/dialog";
import { SimpleDialogComponent } from "../../shared/simple-dialog/simple-dialog.component";
import { OrderService } from "../orders.service";
import { AuthService } from "../../core/auth.service";
import { PolicyTypes } from "../../core/common";
import { ActivatedRoute, ParamMap, Router } from "@angular/router";
import { OwnersService } from "../../shared/owners/owners.service";
import { OrdersCriteria } from "../order";
import { EnumOrderStatus, OrderStatus } from "../../enums/enumOrderStatus";
import { EnumDatetime } from "src/app/enums/enumDatetime";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import { ChartDataset, ChartOptions } from 'chart.js';
import { OrderSummary } from "../orderSummary";
import { NavigatorService } from "src/app/core/navigator.service";
import { NgForm } from "@angular/forms";
import { MatCheckboxChange } from "@angular/material/checkbox";
import { OwnerQueryProcessed } from "src/app/shared/owners/owner";

@Component({
    templateUrl: './orderSummary.component.html'
})

export class OrderSummaryComponent implements OnDestroy {
    @ViewChild('subForm', {static: true}) form: NgForm | undefined;
    orderCriteria: OrdersCriteria | undefined;
    sub: Subscription|undefined;
    sub2: Subscription|undefined;
    sub3: Subscription|undefined;
    subOrderSummaryInfo: Subscription|undefined;
    //To set up the owner component
    showCountries: boolean = true;
    showBrands: boolean = false;
    showMarketplaces: boolean = true;
    ordersSummary : OrderSummary[] | undefined;

    //html fields
    ownerId: string = '';
    countryId: string = '';
    marketplaceId: string = '';
    currentStatus : string | undefined;
    filterOrderId: string = '';

    dates: string = '';
    datesEnum = EnumDatetime;
    datesKeysNumbers: number[] = [];
    
    filterCountryCampaignId: string = '';

    pageEvent: PageEvent | undefined;
    pageIndex: number = 0;
    size: number = 10;

    orderField: string='';
    orderDirection: string='';

    statusEnum = Object.values(EnumOrderStatus);
    isOrdersCancellations = false;
    chartData: ChartDataset[] = [];
    chartLabels: string[] = [];
    chartOptions: ChartOptions = {};

    private errorMessageSubject = new Subject<string>();
    errorMessage$ = this.errorMessageSubject.asObservable();

    
    constructor(public dialog: MatDialog, private orderSearcherService: OrderService, private router:Router,
        private route:ActivatedRoute, public datePipe: DatePipe, private authService: AuthService,
        private ownersService:OwnersService, private navService : NavigatorService) {

        var orderStatusKeys = Object.keys(this.datesEnum).filter(f => !isNaN(Number(f)));
        this.datesKeysNumbers = [...orderStatusKeys.map(function (item) {
            return Number(item);
        })];       
    }    
    ngOnInit() { 
        this.navService.setPreviousUrl(location.pathname);       
        let performFilter = false;
        this.sub = this.ownersService.ownerComponentQueryParameterAction$.pipe(
                switchMap(
                    (ownerData) => 
                    {
                        performFilter = ((ownerData as OwnerQueryProcessed).executeQuery);
                        return this.route.data;
                    }
                )
            ).pipe(
                switchMap(
                    (data) =>
                    {
                        this.isOrdersCancellations = data['isCancellations']??false;
                        return this.route.queryParamMap;   
                    }                   
                )
            ).subscribe((params) =>
            {
                this.processLocalQuery(params);
                this.form?.form.markAsPristine();
                if(performFilter)
                {
                    this.buildSummaryTabs();    
                }
                return this.route.queryParamMap;   
            }); 
        this.subscribeToBuildTabs();  
    }
    private subscribeToBuildTabs() {
        this.subOrderSummaryInfo = this.orderSearcherService.ordersSummary$.subscribe({
            next: (data) => {
                this.ordersSummary = data;
                //Here to load the orders in the status
                if (this.orderCriteria && this.ordersSummary?.length > 0) {
                    //Take the first and load if it wasn't set by query string
                    if (this.currentStatus === undefined) {
                        this.currentStatus = this.ordersSummary[0].orderStatus;
                    }
                    this.orderCriteria.status = this.currentStatus!;
                    this.orderSearcherService.criteriaChanged(this.orderCriteria);
                }
                this.buildGraph(data);
            },
            error: (err) => {
                var error = (<EntityTrackerError>err).friendlyMessage ?? 'Some error';
                this.errorMessageSubject.next(error);
                this.openDialog(error);
            }
        });
    }

    onChangeOrdersCancellations(event:MatCheckboxChange){
        this.isOrdersCancellations = event.checked;
        this.currentStatus = undefined;
        this.buildSummaryTabs();
    }
    //when change tab, reset paginator
    onChangeCriteria(status:string)
    {
        this.resetPaginator();
        this.currentStatus = status;
        if(this.orderCriteria)
        {
            this.orderCriteria.status = this.currentStatus;
            this.orderCriteria.pageNumber = 0;
            this.orderCriteria.pageSize = 10;
            this.orderSearcherService.criteriaChanged(this.orderCriteria);
        }
    }    
       
    
    ngOnDestroy(): void {
        if(this.sub)
            this.sub.unsubscribe();
        if(this.sub2)
            this.sub2.unsubscribe();
        if(this.sub3)
            this.sub3.unsubscribe();
        if(this.subOrderSummaryInfo)
            this.subOrderSummaryInfo.unsubscribe();
    }
    
    openDialog(message: string): void {
        this.dialog.open(SimpleDialogComponent, {
            data: message
        });
    }
    onNewCriteria(data: any) {
        if(this.ownerId !== data.ownerId || this.countryId !== data.countryId || this.marketplaceId !== data.marketplaceId)
            this.form?.form.markAsDirty(); 

        this.ownerId = data.ownerId;
        this.countryId = data.countryId;
        this.marketplaceId = data.marketplaceId; 
    }  

    protected onPerformSearch(): void {
        this.resetPaginator();
        this.buildSummaryTabs();
    }
    resetPaginator() {
        this.pageIndex = 0;
        this.form?.form.markAsPristine();
        this.currentStatus = undefined;
    }
    authorize(policy: PolicyTypes): boolean {
        return this.authService.authorize(policy);
    }

    private buildSummaryTabs(): void {
        
        if (this.ownerId == "") {
            this.ownerId = "ALL";
        }
        let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == this.isOrdersCancellations);
        let onlyStatusNames = status.map(x => (x.Description ));
        this.orderCriteria = new OrdersCriteria(this.ownerId, this.countryId, this.marketplaceId, this.filterOrderId,
            '','','','','','','','','','','',this.pageIndex, 10, '', '',
            this.dates, this.filterCountryCampaignId, onlyStatusNames);
        this.orderSearcherService.summaryCriteriaChanged(this.orderCriteria);        
    } 
    private buildGraph(data: OrderSummary[]) {   
        let numberPreContract = 0;
        let numberContract=0;
        let numberDispatched=0;
        let numberCustomer=0;
        data.forEach(element=>{
            let upperOrderStatus = element.orderStatus.toLocaleUpperCase();
            if(upperOrderStatus=="PREPROCESSED" || upperOrderStatus=="PROCESSED"){
                numberPreContract+= element.ordersCount ??0;
            }
            else if(upperOrderStatus=="CONFIRMED-TO-CUSTOMER" || upperOrderStatus=="DELIVERY-DATE-CONFIRMED"
                || upperOrderStatus=="DELIVERED"){
                    numberDispatched+= element.ordersCount ??0;
            }
            else if(upperOrderStatus=="VALIDATED" || upperOrderStatus=="PENDING-SIGNATURE"){
                numberCustomer+= element.ordersCount ??0;
            }
            else{
                numberContract+= element.ordersCount ??0;
            }
        });

        this.chartLabels = ['MK SIDE', 'COUNTRY SIDE', 'DISPATCHED', 'CUSTOMER SIDE'];
        this.chartData =  [
            {
                data: [numberPreContract, numberContract, numberDispatched, numberCustomer],
                // ⤵️ Add these
                pointHitRadius: 15, // expands the hover 'detection' area
                pointHoverRadius: 8, // grows the point when hovered
            }
            ];
        this.chartOptions = {
            plugins: {
                legend: {
                display: true
                },
        
                tooltip: {
                    // ⤵️ tooltip main styles
                    backgroundColor: 'white',
                    displayColors: false, // removes unnecessary legend
                    padding: 10,
            
                    // ⤵️ title
                    titleColor: '#2D2F33',
                    titleFont: {
                        size: 18
                    },
            
                    // ⤵️ body
                    bodyColor: '#2D2F33',
                    bodyFont: {
                        size: 13
                    }
                }
            
            }
        }
    }
   
    private processLocalQuery(params:ParamMap) {
        if( params.get('orderId'))
        {
            this.filterOrderId = params.get('orderId')!;
        }
        if( params.get('dates'))
        {
            this.dates = params.get('dates')!;
        }   
        if(params.get('status') && params.get('status')!== null)
        {
            this.currentStatus = params.get('status')!;

        }      
        if( params.get('countryCampaignId'))
        {
            this.filterCountryCampaignId = params.get('countryCampaignId')!;
        }
        
        if( params.get('pageNumber') && !isNaN(+params.get('pageNumber')!))
        {
            this.pageIndex = +params.get('pageNumber')!;
        }
        if(params.get('pageSize') && !isNaN(+params.get('pageSize')!))
        {
            this.size = +params.get('pageSize')!;
        } 
    }

}

Esto es lo que tengo:

import { ComponentFixture, TestBed, fakeAsync } from "@angular/core/testing";
import { Component, Input } from "@angular/core";
import { FormGroup, FormsModule, ReactiveFormsModule } from "@angular/forms";
import { MatDialogModule } from "@angular/material/dialog";
import { provideHttpClientTesting } from "@angular/common/http/testing";
import { of } from "rxjs";
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalService } from "@azure/msal-angular";
import { By } from "@angular/platform-browser";
import { DatePipe } from "@angular/common";
import { MatPaginatorModule } from "@angular/material/paginator";
import { MatNativeDateModule } from "@angular/material/core";
import { MatDatepickerModule } from "@angular/material/datepicker";
import { MatFormFieldModule } from "@angular/material/form-field";
import { MatIconModule } from "@angular/material/icon";
import { MatTableModule } from "@angular/material/table";
import { BrowserAnimationsModule } from "@angular/platform-browser/animations";
import { OrderSummaryComponent } from "./orderSummary.component";
import { OrderService } from "../orders.service";
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from "src/app/app.module";
import { OrderSummary } from "../orderSummary";
import { OrderStatus } from "src/app/enums/enumOrderStatus";
import { OrdersCriteria } from "../order";
import { NavigatorService } from "src/app/core/navigator.service";
import { MatCheckboxModule } from "@angular/material/checkbox";
import { NgChartsModule } from "ng2-charts";
import { provideHttpClient, withInterceptorsFromDi } from "@angular/common/http";
import { ActivatedRoute, RouterModule } from "@angular/router";

describe('OrderSummaryComponent', () => {
  let ordersSummaryMocked:OrderSummary[] = [
    {
      orderStatus:'created',
      countrySource:'ES',
      ordersCount:2,
      position:1,
      selected:false
    },
    {
      orderStatus:'validated',
      countrySource:'ES',
      ordersCount:3,
      position:2,
      selected:false
    }
  ];
  let component: OrderSummaryComponent;
  let fixture: ComponentFixture<OrderSummaryComponent>;
  let mockedTypedService:OrderService;
  let mockService;

  @Component({
    selector: 'pm-owners',
    template: '<p>MockOwnerComponent</p>'
  })
  class MockOwnerComponent { 
    @Input() showCountries: boolean = true;
    @Input() showMarketplaces: boolean = true;
    @Input() showBrands: boolean = false;
    @Input() useMarketplaceId: boolean = false;
    @Input() ownerRequired: boolean = false;
    @Input() countryRequired: boolean = false;
    @Input() form: FormGroup | undefined;
    @Input() submitted: boolean = false;
    @Input() firstLabel: string = 'ALL';
  }

  @Component({
    selector: 'wb-loading-spinner',
    template: '<p>LoadingSpinnerComponent</p>'
  })
  class MockLoadingSpinnerComponent {}

  @Component({
    selector: 'order-list',
    template: '<p>Order list</p>'
  })
  class MockOrderList {
    @Input() isSummary: boolean = true;
    @Input() formDirty: boolean = true;
  }
@Component({selector: 'mat-tab-nav-bar', template:''})
class MockTabNavBar{}

@Component({selector: 'a[mat-tab-link]', template:''})
class MockTabLink{
  @Input() tabPanel:any
}

  

  beforeEach(async () => {

    mockService = jasmine.createSpyObj(['summaryCriteriaChanged']);
    mockService.ordersSummary$ = of(ordersSummaryMocked);            

    await TestBed.configureTestingModule({
    declarations: [OrderSummaryComponent, MockOwnerComponent, MockLoadingSpinnerComponent, MockOrderList, MockTabNavBar, MockTabLink],
    imports: [BrowserAnimationsModule, MatDialogModule, MatTableModule, NgChartsModule,
        MatPaginatorModule, MatDatepickerModule, MatFormFieldModule, MatNativeDateModule, MatIconModule, MatCheckboxModule,
        FormsModule, ReactiveFormsModule, RouterModule],
    providers: [
        {
            provide: OrderService, useValue: mockService
        },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
                  data: of({ resolvedData: { campaignDetail: {}, error: null } }),
                  parent: {
                    data: of({ resolvedData: { campaignDetail: {}, error: null } })
                }
                }
          }
        },
        MsalService,
        DatePipe,
        NavigatorService,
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

    fixture = TestBed.createComponent(OrderSummaryComponent);
    mockedTypedService = TestBed.inject(OrderService);
    component = fixture.componentInstance;    
    fixture.detectChanges();   
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
  it('should draw the order summary states once the service is called', fakeAsync(() => {
    let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == false);
    let onlyStatusNames = status.map(x => (x.Description ));
    let criteria = new OrdersCriteria('ES', 'ES', '', '',
      '','','','','','','','','','','',1, 10, '', '',
      '', '', onlyStatusNames);
    mockedTypedService!.summaryCriteriaChanged(criteria);
    
    expect(component.ordersSummary?.length).toBe(ordersSummaryMocked.length);

    let table = fixture.debugElement.query(By.css('.summaryTable > .mat-tab-link-container > .mat-tab-list > .mat-tab-links'));
    let title = fixture.debugElement.query(By.css('.title'));
    if(title)
    {
      const titleHtml = title.nativeElement.firstChild;
      expect(titleHtml.innerText).toBe('Orders Summary');
    }   
    else
      expect(title).toBeDefined();
    if(table)
    {
      const tableContainerHtml = table.nativeElement;
      expect(tableContainerHtml.children.length).toBe(ordersSummaryMocked.length);
    }
    else
      expect(table).toBeDefined();
  }));
});
