Ahora necesito cubrir este (inclusos los métodos privados si se puede):

import { Component, OnDestroy, ViewChild } from "@angular/core";
import { Subject, Subscription, switchMap } from "rxjs";
import { PageEvent } from '@angular/material/paginator';
import { FormGroup, FormControl, NgForm } from '@angular/forms';
import { DatePipe } from "@angular/common";
import { MatDialog } from "@angular/material/dialog";
import { SimpleDialogComponent } from "../../shared/simple-dialog/simple-dialog.component";
import { OrderService } from "../orders.service";
import { AuthService } from "../../core/auth.service";
import { PolicyTypes } from "../../core/common";
import { ActivatedRoute, ParamMap, Router } from "@angular/router";
import { OwnersService } from "../../shared/owners/owners.service";
import { PricingListService } from "../../shared/pricingList/pricingList.service";
import { OrdersCriteria } from "../order";
import { EnumOrderStatus } from "../../enums/enumOrderStatus";
import { NavigatorService } from "src/app/core/navigator.service";
import { OwnerQueryProcessed } from "src/app/shared/owners/owner";


@Component({
    templateUrl: './orderSearcher.component.html'
})

export class OrderSearcherComponent implements OnDestroy {
    @ViewChild('subForm', {static: true}) form: NgForm | undefined;
    orderCriteria: OrdersCriteria | undefined;
    sub: Subscription|undefined;
    sub2: Subscription|undefined;
    //To set up the owner component
    showCountries: boolean = true;
    showBrands: boolean = false;
    showMarketplaces: boolean = true;

    //html fields
    ownerId: string = '';
    countryId: string = '';
    marketplaceId: string = '';

    filterOrderId: string = '';

    status: string = '';
    statusEnum = EnumOrderStatus;
    statusKeysNumbers: number[] = [];
    
    filterCampaignId: string = '';
    filterCustomerVehicle: string = '';
    purchaseRange = new FormGroup({
        start: new FormControl(),
        end: new FormControl()
    });
    lastUpdateRange = new FormGroup({
        start: new FormControl(),
        end: new FormControl()
    });
    haveInsuranceReference:boolean=false;
    insuranceReference:string='';
    havePlateNumber:boolean=false;
    plateNumber:string='';

    policyTypesEnum = PolicyTypes;
    pageEvent: PageEvent | undefined;
    pageIndex: number = 0;
    pageSize: number = 10;

    purchaseRangeStart: string='';
    purchaseRangeEnd: string='';
    lastUpdateRangeStart: string='';
    lastUpdateRangeEnd: string='';
    orderField: string='';
    orderDirection: string='';

    private errorMessageSubject = new Subject<string>();
    errorMessage$ = this.errorMessageSubject.asObservable();

    constructor(public dialog: MatDialog, private orderSearcherService: OrderService, private router:Router,
        private route:ActivatedRoute, public datePipe: DatePipe, private authService: AuthService,private ownersService:OwnersService,
        private pricingsListService: PricingListService, private navService : NavigatorService) {

        var orderStatusKeys = Object.keys(this.statusEnum).filter(f => !isNaN(Number(f)));
        this.statusKeysNumbers = [...orderStatusKeys.map(function (item) {
            return Number(item);
        })];
    }    
    ngOnInit() {

        this.navService.setPreviousUrl(location.pathname);
       
        let performFilter = false;
        this.sub = this.ownersService.ownerComponentQueryParameterAction$.pipe(
        switchMap((ownerData) => 
        {
            performFilter = ((ownerData as OwnerQueryProcessed).executeQuery);
            return this.route.queryParamMap;   

        })).subscribe((params) =>
        {
            this.processLocalQuery(params);
            this.form?.form.markAsPristine();
            if(performFilter)
                this.performFilter(); 
        }); 
    }
    
    ngOnDestroy(): void {
        if(this.sub)
            this.sub.unsubscribe();
        if(this.sub2)
            this.sub2.unsubscribe();
    }
    
    openDialog(message: string): void {
        this.dialog.open(SimpleDialogComponent, {
            data: message
        });
    }
    onOwnersChanged(data: any){
        let setDirty:boolean=false;
        setDirty = (this.ownerId !== data.ownerId || this.countryId !== data.countryId || this.marketplaceId !== data.marketplaceId);
        this.ownerId = data.ownerId;
        this.countryId = data.countryId;
        this.marketplaceId = data.marketplaceId;  
        if(setDirty && data.setDirty)
        {
            this.form?.form.markAsDirty(); 
        }
    }

    clearPurchaseDate($event: Event) {
        $event.stopPropagation();
        this.form?.form.markAsDirty(); 
        this.purchaseRange = new FormGroup({
            start: new FormControl(),
            end: new FormControl()
        });
    }
    clearLastUpdateDate($event: Event) {
        $event.stopPropagation();
        this.form?.form.markAsDirty(); 
        this.lastUpdateRange = new FormGroup({
            start: new FormControl(),
            end: new FormControl()
        });
    }
    onChange($event:any)
    {
      this.form?.form.markAsDirty(); 
    }
    protected onPerformSearch(): void {
        this.resetPaginator();
        this.performFilter();
    }
    resetPaginator() {
        this.pageIndex = 0;
        this.form?.form.markAsPristine();
    }
    authorize(policy: PolicyTypes): boolean {
        return this.authService.authorize(policy);
    }

    private performFilter(): void {
        let crs = this.purchaseRange.value.start;
        if (crs !== undefined) {
            this.purchaseRangeStart = this.datePipe.transform(crs, 'yyyy-MM-dd')??'';
        }

        let cre = this.purchaseRange.value.end;
        if (cre !== undefined) {
            this.purchaseRangeEnd = this.datePipe.transform(cre, 'yyyy-MM-dd')??'';
        }

        let mrs = this.lastUpdateRange.value.start;
        if (mrs !== undefined) {
            this.lastUpdateRangeStart = this.datePipe.transform(mrs, 'yyyy-MM-dd')??'';
        }

        let mre = this.lastUpdateRange.value.end;
        if (mre !== undefined) {
            this.lastUpdateRangeEnd = this.datePipe.transform(mre, 'yyyy-MM-dd')??'';
        }

        if (this.ownerId == "") {
            this.ownerId = "ALL";
        }
        let haveInsuranceReferenceAPI = "off";
        let havePlateNumberAPI = "off";
        if(this.haveInsuranceReference){
            haveInsuranceReferenceAPI = "on";
        }
        if(this.havePlateNumber){
            havePlateNumberAPI = "on";
        }
        this.orderCriteria = new OrdersCriteria(this.ownerId, this.countryId, this.marketplaceId, this.filterOrderId,
            this.status, this.filterCampaignId, this.filterCustomerVehicle, this.purchaseRangeStart, this.purchaseRangeEnd,
            this.lastUpdateRangeStart, this.lastUpdateRangeEnd, haveInsuranceReferenceAPI, this.insuranceReference, havePlateNumberAPI,
            this.plateNumber, this.pageIndex, this.pageSize, '', '');
        this.orderSearcherService.criteriaChanged(this.orderCriteria);
    } 
   
    private processLocalQuery(params:ParamMap) {
        if( params.get('orderId'))
        {
            this.filterOrderId = params.get('orderId')!;
        }
        if( params.get('status'))
        {
            this.status = params.get('status')!;
        }        
        if( params.get('campaignId'))
        {
            this.filterCampaignId = params.get('campaignId')!;
        }
        if( params.get('customerVehicle'))
        {
            this.filterCustomerVehicle = params.get('customerVehicle')!;
        }        
        if (params.get('purchaseRangeStart') || params.get('purchaseRangeEnd')) {
            this.purchaseRange.patchValue(
                {
                    start: params.get('purchaseRangeStart') ?? '',
                    end: params.get('purchaseRangeEnd') ?? ''
                });
        }
        if (params.get('lastUpdateRangeStart') || params.get('lastUpdateRangeEnd')) {
            this.lastUpdateRange.patchValue(
                {
                    start: params.get('lastUpdateRangeStart') ?? '',
                    end: params.get('lastUpdateRangeEnd') ?? ''
                });
        }
        if( params.get('haveInsuranceReference'))
        {
            this.haveInsuranceReference = (params.get('haveInsuranceReference')! =="on") ? true : false;
        }
        if( params.get('insuranceReference'))
        {
            this.insuranceReference = params.get('insuranceReference')!;
        }
        if( params.get('havePlateNumber'))
        {
            this.havePlateNumber = (params.get('havePlateNumber')! =="on") ? true : false;
        }
        if( params.get('plateNumber'))
        {
            this.plateNumber = params.get('plateNumber')!;
        }
        if( params.get('pageNumber') && !isNaN(+params.get('pageNumber')!))
        {
            this.pageIndex = +params.get('pageNumber')!;
        }
        if(params.get('pageSize') && !isNaN(+params.get('pageSize')!))
        {
            this.pageSize = +params.get('pageSize')!;
        } 
    }

}