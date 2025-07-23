Este es el html:

<div class="row omega-search-nav">
    <div class="col">
        <h2>
            Order ({{orderDetail?.id}} - {{orderDetail?.orderStatus}})
        </h2>
    </div>     
    <div class="col text-right" *ngIf="orderDetail">
        <button type="button" class="btn btn-info btn-sm report-button" *ngIf="authorize(policyTypesEnum.ExchangeOrdersManagement)"
            data-placement="top" title="Exchange Reference" 
            (click)="exchangeReference()">
                <span class="bi bi-pencil-fill" aria-hidden="true"></span> Exchange
        </button>      
        <button type="button" class="btn btn-info btn-sm report-button" *ngIf="authorize(policyTypesEnum.StockControl)"
            data-placement="top" title="Change current order status" 
            (click)="openModalChangeOrderStatus(orderDetail)">
                <span class="bi bi-pencil-fill" aria-hidden="true"></span> Edit Status
        </button>      
    </div>
</div>
<div class="grid-content" *ngIf="orderDetail">
    <div class="col">
        <div class="card card-default">
            <div class="card-header">
                Campaign identifiers
            </div>
            <div class="card-body row">
                <div class="col-sm-6 col-md-3">
                    <label>Campaign Omega Id</label>
                    <div class="form-control">
                        <a (click)="navigateToCampaignDetail(orderDetail!.campaignInfo.campaignOmegaId!, orderDetail!.owner)"
                            class="text-left btn btn-link"
                            title="InternalId / OmegaId">{{orderDetail!.omegaId}}</a>
                    </div>
                </div>
                <div class="col-sm-6 col-md-3">
                    <label>Campaign Country Id</label>
                    <div class="form-control">
                        {{orderDetail!.campaignInfo.campaignCountryId}}
                    </div>
                </div>
                <div class="col-sm-12 col-md-6">
                    <label>Campaign Name</label>
                    <div class="form-control">
                        {{orderDetail!.campaignInfo.campaignName}}
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div class="col">
        <div class="card card-default">
            <div class="card-header">
                Order identifiers
            </div>
            <div class="card-body">
                <div class="row">
                    <div class="col-sm-12 col-md-12 col-lg-4" *ngIf="orderDetail!.mkOrderId">
                        <label>Marketplace Header Id </label>
                        <a data-bs-target="#editMarketplaceHeaderId" class="btn btn-sm btn-outline-secondary" data-bs-toggle="modal"><span class="bi bi-pencil-fill"></span></a>
                        <div class="modal" id="editMarketplaceHeaderId" tabindex="-1" role="dialog" aria-labelledby="myModal-label">
                            <div class="modal-dialog" role="document">
                                <div class="modal-content">
                                    <div class="modal-header">
                                        <h4 class="modal-title" id="myModal-label">Edit Marketplace Header Id: <b id="CampaignIDHeader2"></b></h4>
                                        <button type="button" class="close" data-bs-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                                    </div>

                                    <div id="changemkid" >
                                        <div class="modal-body">
                                            <input type="text"
                                                id="mkOrderId"
                                                class="form-control"
                                                maxlength="100"
                                                required
                                                name="mkOrderId"
                                                [(ngModel)]='newMkOrderId'>
                                        </div>
                                        <div class="modal-footer">
                                            <input type="submit"
                                                value="Save"
                                                class="btn btn-secondary"                                                
                                                (click)="onSubmitMarketplaceHeaderId()" />
                                            <button type="button" class="btn btn-outline-secondary" data-bs-dismiss="modal">Close</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="form-control">
                            <a title="Go to amazon" *ngIf="orderDetail.marketplaceType == 'Amz'"
                                href="https://sellercentral.amazon.es/orders-v3/order/{{orderDetail!.mkOrderId}}">
                                {{orderDetail!.mkOrderId}}</a>

                            <div *ngIf="orderDetail.marketplaceType != 'Amz'">{{orderDetail!.mkOrderId}}</div>
                        </div>
                    </div>
                    
                    <div class="col-sm-6 col-md-6 col-lg-4">
                        <label>Marketplace Id</label>
                        <div class="form-control">
                           {{orderDetail!.countryMarketplaceId}}
                        </div>
                    </div>
                    <div class="col-sm-6 col-md-6  col-lg-4">
                        <label>Omega Id</label>
                        <div class="form-control">
                            {{orderDetail!.omegaId}}
                        </div>
                    </div>
                    <div class="col-sm-6 col-md-6  col-lg-4">
                        <label>BillingAgreement Id</label>
                        <div class="form-control">
                            {{orderDetail!.amazonBillingAgreementId}}
                        </div>
                    </div>
                    <div class="col-sm-6 col-md-3 col-lg-3">
                        <label>Country MarketplaceId</label>
                        <div class="form-control">
                            {{orderDetail!.countryMarketplaceId}}
                        </div>
                    </div>

                    <div class="col-sm-6 col-md-3 col-lg-2">
                        <label>Marketplace Type</label>
                        <div class="form-control">
                            {{orderDetail!.marketplaceType}}
                        </div>
                    </div>

                    <div class="col-sm-6 col-md-12  col-lg-3">
                        <label>Guid</label>
                        <div class="form-control">
                            {{orderDetail!.guidIdentification}}
                        </div>
                    </div>
                    
                </div>
            </div>
        </div>
    </div>
    <div class="col">
        <div class="card card-default">
            <div class="card-header">
                Pricing Conditions
            </div>
            <div class="card-body row">
                <div class="col-sm-4 col-md-6 col-lg-2">
                    <label>Pricing Id</label>
                    <div class="form-control">
                        {{orderDetail!.orderPricingInfo.pricingId}}
                    </div>
                </div>
                <ng-container *ngIf="orderDetail.orderPricingInfo.price == null || orderDetail.orderPricingInfo.price == 0">
                    <!--Leasing (Pricing)-->
                    <ng-container *ngIf="orderDetail.orderPricingInfo.yearKms != null">
                        <div class="col-sm-6 col-md-6 col-lg-2">
                            <label>Month Fee (€/mes)</label>
                            <div class="form-control">
                                {{orderDetail!.orderPricingInfo.monthFee}}
                            </div>
                        </div>
                        <div class="col-sm-6 col-md-6 col-lg-2">
                            <label>Term In Months</label>
                            <div class="form-control">
                                {{orderDetail!.orderPricingInfo.termInMonths}}
                            </div>
                        </div>
                        <div class="col-sm-6 col-md-6 col-lg-2">
                            <label>Year Kms</label>
                            <div class="form-control">
                                {{orderDetail!.orderPricingInfo.yearKms}}
                            </div>
                        </div>
                    </ng-container>
                    <!--Loan-->
                    <ng-container *ngIf="orderDetail.orderPricingInfo.yearKms == null">
                        <div class="col-sm-6 col-md-6 col-lg-2">
                            <label>Month Fee (€/mes)</label>
                            <div class="form-control">
                                {{orderDetail!.orderPricingInfo.monthFee}}
                            </div>
                        </div>
                        <div class="col-sm-6 col-md-6 col-lg-2">
                            <label>Term In Months</label>
                            <div class="form-control">
                                {{orderDetail!.orderPricingInfo.termInMonths}}
                            </div>
                        </div>
                    </ng-container>
                </ng-container>
                <ng-container *ngIf="orderDetail.orderPricingInfo.price != null && orderDetail.orderPricingInfo.price != 0">
                    <!--Sale-->
                    <div class="col-sm-6 col-md-6 col-lg-2">
                        <label>Price</label>
                        <div class="form-control">
                            {{orderDetail!.orderPricingInfo.price}}
                        </div>
                    </div>
                </ng-container>
            </div>
        </div>
    </div>
    <div class="col" *ngIf="orderDetail!.estimatedDeliveryDate || orderDetail!.kmatDelivery??'' != ''">
        <div class="card card-default">
        <div class="card-header">
                Delivery Information
            </div>
            <div class="card-body row">
                <div class="col-md-6">
                    <label>Estimated Delivery Date:</label>
                    <div class="form-control">
                        {{orderDetail!.estimatedDeliveryDate | date : "yyyy-MM-dd HH:mm:ss"}}
                    </div>
                </div>
                <div class="col-md-6">
                    <label>Km at Delivery:</label>
                    <div class="form-control">
                        {{orderDetail!.kmatDelivery}}

                        <button *ngIf="orderDetail.orderStatus == 'delivered' && authorize(policyTypesEnum.ALDAdmin)"
                            type="button" class="btn btn-sm btn-primary" data-bs-toggle="modal" data-placement="top" 
                            title="Change KM at Delivery" data-bs-target="#editKmdelivery">
                            <span class="bi bi-pencil-fill" aria-hidden="true"></span></button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="col" *ngIf="orderDetail!.numberPlate??''!='' || orderDetail!.insuranceReference??''!='' 
        || orderDetail!.iban??''!='' || orderDetail!.vehicleReadinessDate || orderDetail!.accountName??''!=''
        || orderDetail!.startDate">
        <div class="card card-default">
            <div class="card-header">
                Delivery Partner Information
            </div>
            <div class="card-body row">
                    <div class="col-sm-12 col-md-4 col-lg-2">
                        <label>Number Plate:</label>
                        <span class="plate-number">{{orderDetail!.numberPlate}}</span>
                    </div>
                    <div class="col-sm-12 col-md-4 col-lg-2">
                        <label>Insurance Reference:</label>
                        {{orderDetail!.insuranceReference}}
                    </div>
                    <div class="col-sm-12 col-md-4 col-lg-2">
                        <label>IBAN:</label>
                        {{orderDetail!.iban}}
                    </div>
                    <div class="col-sm-12 col-md-4 col-lg-2">
                        <label>Account Name:</label>
                        {{orderDetail!.accountName}}
                    </div>
                    <div class="col-sm-12 col-md-4 col-lg-2">
                        <label>Start Date:</label>
                        {{orderDetail!.startDate | date : "yyyy-MM-dd HH:mm:ss"}}
                    </div>
                    <div class="col-sm-12 col-md-4 col-lg-2">
                        <label>Vehicle Readiness Date:</label>
                        {{orderDetail!.vehicleReadinessDate | date : "yyyy-MM-dd HH:mm:ss"}}
                    </div>
            </div>
        </div>
    </div>

    <div class="col" *ngIf="orderDetail!.countryURI??''!=''">
        <div class="card card-default">
            <div class="card-header">
                Country Validation Information
            </div>
            <div class="card-body row">
                <div class="col-sm-12 col-lg-8">
                    <label>Country Uri</label>
                    <a title="Go to countryURI" class="btn btn-link d-lg-none d-md-none d-sm-none" target="_blank" href="{{orderDetail!.countryURI}}">Go to the country contract uri</a>
                    <a title="Go to countryURI" class="btn btn-link d-none d-sm-block" target="_blank" href="{{orderDetail!.countryURI}}">{{orderDetail!.countryURI}}</a>
                </div>

                <div class="col-sm-12 col-lg-4">
                    <label>Country Validation Date:</label>
                    {{orderDetail!.countryValidationDate | date : "yyyy-MM-dd HH:mm:ss"}}
                </div>
            </div>
        </div>
    </div>

    <div class="col"
    *ngIf="orderDetail!.cancelationReason??''!='' || orderDetail!.returnInformation.kmrunatReturnRequestDay??''!='' 
        || orderDetail!.returnInformation.damageConditions??''!='' || orderDetail!.returnInformation.returnOutcome??''!='' 
        || orderDetail!.returnInformation.returnOutcomeDay || orderDetail!.returnInformation.returnDate 
        || orderDetail!.returnInformation.address1??''!='' || orderDetail!.returnInformation.address2??''!=''
        || orderDetail!.returnInformation.businessName??''!='' || orderDetail!.returnInformation.city??''!=''
        || orderDetail!.returnInformation.fulfilmentType??''!='' || orderDetail!.returnInformation.locationCode??''!=''
        || orderDetail!.returnInformation.postCode??''!='' ">
        <div class="card card-default">
            <div class="card-header">
                <h4>Cancelation/Return Information</h4>
            </div>
            <div class="card-body row">
                <div *ngIf="orderDetail!.cancelationReason??''!='' || orderDetail!.returnInformation.kmrunatReturnRequestDay??''!='' 
                || orderDetail!.returnInformation.damageConditions??''!='' || orderDetail!.returnInformation.returnOutcome??''!='' 
                || orderDetail!.returnInformation.returnOutcomeDay">
                    <div class="col-md-12">
                        <label>Cancelation Reason:</label>
                        {{orderDetail!.cancelationReason}}
                    </div>
                    <div class="col-md-3">
                        <label>Km run at Return Request Day:</label>
                        {{orderDetail!.returnInformation.kmrunatReturnRequestDay}}
                    </div>
                    <div class="col-md-3">
                        <label>Return Outcome:</label>
                        {{orderDetail!.returnInformation.returnOutcome}}
                    </div>
                    <div class="col-md-3">
                        <label>Return Outcome day:</label>
                        {{orderDetail!.returnInformation.returnOutcomeDay}}
                    </div>
                    <div class="col-md-12">
                        <label>Damage Conditions:</label>
                        {{orderDetail!.returnInformation.damageConditions}}
                    </div>
                </div>

                <div *ngIf="orderDetail!.returnInformation.returnDate 
                || orderDetail!.returnInformation.address1??''!='' || orderDetail!.returnInformation.address2??''!=''
                || orderDetail!.returnInformation.businessName??''!='' || orderDetail!.returnInformation.city??''!=''
                || orderDetail!.returnInformation.fulfilmentType??''!='' || orderDetail!.returnInformation.locationCode??''!=''
                || orderDetail!.returnInformation.postCode??''!='' ">
                    <div class="col-md-3">
                        <label>Return Date:</label>
                        {{orderDetail!.returnInformation.returnDate | date : "yyyy-MM-dd HH:mm:ss"}}
                    </div>
                    <div class="col-md-3">
                        <label>Address1:</label>
                        {{orderDetail!.returnInformation.address1}}
                    </div>
                    <div class="col-md-3">
                        <label>Address2:</label>
                        {{orderDetail!.returnInformation.address2}}
                    </div>
                    <div class="col-md-3">
                        <label>BusinessName:</label>
                        {{orderDetail!.returnInformation.businessName}}
                    </div>
                    <div class="col-md-3">
                        <label>City:</label>
                        {{orderDetail!.returnInformation.city}}
                    </div>
                    <div class="col-md-3">
                        <label>Fulfilment Type:</label>
                        {{orderDetail!.returnInformation.fulfilmentType}}
                    </div>
                    <div class="col-md-3">
                        <label>Location Code:</label>
                        {{orderDetail!.returnInformation.locationCode}}
                    </div>
                    <div class="col-md-2">
                        <label>Post Code:</label>
                        {{orderDetail!.returnInformation.postCode}}
                    </div>
                </div>
            </div>
        </div>
    </div>   
    <div class="row">
        <div class="clearfix">
          <nav mat-tab-nav-bar [tabPanel]="tabPanel">
            <a mat-tab-link 
            [routerLink]="['evolution']" queryParamsHandling="preserve"
            [queryParams]="queryParams"
            routerLinkActive
            #rla1="routerLinkActive"
            [active]="rla1.isActive">
                Evolution
            </a>       
            <a mat-tab-link 
            [routerLink]="['requests']" queryParamsHandling="preserve"
            [queryParams]="queryParams"
            routerLinkActive
            #rla2="routerLinkActive"
            [active]="rla2.isActive">
                Requests
            </a>     
            <a mat-tab-link 
            [routerLink]="['submissions']" queryParamsHandling="preserve"
            [queryParams]="queryParams"
            routerLinkActive
            #rla4="routerLinkActive"
            [active]="rla4.isActive">
                Submissions
            </a>
            <a mat-tab-link 
            [routerLink]="['transactions']" queryParamsHandling="preserve"
            [queryParams]="queryParams"
            routerLinkActive
            #rla3="routerLinkActive"
            [active]="rla3.isActive">
                Transactions
            </a>     
          </nav>
          <mat-tab-nav-panel #tabPanel>
            <router-outlet></router-outlet>  
          </mat-tab-nav-panel>
        </div>
    </div> 
    <div class="modal" id="editKmdelivery" tabindex="-1" role="dialog" aria-labelledby="myModal-label">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <button type="button" class="close" data-bs-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                    <h4 class="modal-title" id="myModal-label">Edit Km at delivery for order: <b id="CampaignIDHeader2"></b></h4>
                </div>
                <form asp-action="OrderDeliveryKmsChange">
                    <input type="hidden" asp-for="Id" />
                    <input type="hidden" asp-for="OrderStatus" />
                    <div class="modal-body">
                        <label>Kms at delivery:</label>
                        <input type="text"
                            id="mkOrderId"
                            class="form-control"
                            maxlength="100"
                            required
                            name="mkOrderId"
                            [(ngModel)]='orderDetail.kmatDelivery'>
                    </div>
                    <div class="modal-footer">
                        <input type="submit"
                            value="Save Kms At Delivery"
                            class="btn btn-secondary"                                                
                            (click)="onSubmitKmDelivery()" />
                        <button type="button" class="btn btn-outline-secondary" data-bs-dismiss="modal">Close</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <div class="col-sm-12 text-left">
        <button class='btn btn-outline-secondary'               
                (click)='onBack()'>
                Back to List
        </button>
    </div>
</div>