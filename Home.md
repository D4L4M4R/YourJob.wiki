Ahora necesito que me hagas tests para cubrir el 80% de esto:

import { HttpClient, HttpHeaders, HttpParams } from "@angular/common/http";
import { catchError, map, switchMap, Subject, Observable } from "rxjs";
import { Injectable } from "@angular/core";
import { OmegaServiceBase } from "../core/omegaServiceBase.service";
import { OrdersCriteria, IOrder, PaginatedOrder, OrderExchangeDTO, Order } from "./order";
import { EntityTrackerError } from "../core/entityTrackerError";
import { environment } from "src/environments/environment";
import { OrderSummary } from "./orderSummary";
import { IOrderViewModel } from "./orderDetail/orderViewModel";
import { OrderStatusData } from "./orderDetail/changeStatus/changeOrderStatusData";
import { OrderStatus } from "../enums/enumOrderStatus";
import { OrderPatchDTO } from "./orderDetail/changeStatus/orderPatch";
import { Operation, compare } from "fast-json-patch";

@Injectable({
  providedIn: 'root'
})
export class OrderService extends OmegaServiceBase {
  private ownersUrl = `${environment.omegaConsoleAPIUrl}Owners/`;
  private ordersUrl = 'Orders';
  private patchOrdersUrl = `${environment.uriOmega}Orders/`;
  private ordersSummaryUrl = 'OrdersSummary';

  constructor(private http: HttpClient) {
    super();
  }

  private orderSearcherTypeSubject = new Subject<OrdersCriteria>();
  orderSearcherTypeAction$ = this.orderSearcherTypeSubject.asObservable();

  orders$ = this.orderSearcherTypeAction$
    .pipe
    (
      //If we change the criteria, cancel the previous
      switchMap(orderSearcherCriteria => {
        let params = new HttpParams();
        if (orderSearcherCriteria !== undefined) {
          if (orderSearcherCriteria.orderId)
            params = params.append('orderId', orderSearcherCriteria.orderId);
          if (orderSearcherCriteria.purchaseRangeStart !== '' && orderSearcherCriteria.purchaseRangeStart !== undefined && orderSearcherCriteria.purchaseRangeStart !== null) {
            params = params.append('purchaseDateFrom', orderSearcherCriteria.purchaseRangeStart);
          }
          if (orderSearcherCriteria.purchaseRangeEnd !== '' && orderSearcherCriteria.purchaseRangeEnd !== undefined && orderSearcherCriteria.purchaseRangeEnd !== null) {
            params = params.append('purchaseDateTo', orderSearcherCriteria.purchaseRangeEnd);
          }
          if (orderSearcherCriteria.lastUpdateRangeStart !== '' && orderSearcherCriteria.lastUpdateRangeStart !== undefined && orderSearcherCriteria.lastUpdateRangeStart !== null) {
            params = params.append('CreationDateFrom', orderSearcherCriteria.lastUpdateRangeStart);
          }
          if (orderSearcherCriteria.lastUpdateRangeEnd !== '' && orderSearcherCriteria.lastUpdateRangeEnd !== undefined && orderSearcherCriteria.lastUpdateRangeEnd !== null) {
            params = params.append('CreationDateTo', orderSearcherCriteria.lastUpdateRangeEnd);
          }
          if (orderSearcherCriteria.countryId)
            params = params.append('countryCountryCodes', orderSearcherCriteria.countryId);
          if (orderSearcherCriteria.marketplaceDelegationId)
            params = params.append('marketplaceDelegationId', orderSearcherCriteria.marketplaceDelegationId);
          if (orderSearcherCriteria.status)
            params = params.append('Status', orderSearcherCriteria.status);
          if (orderSearcherCriteria.campaignId)
            params = params.append('campaignIdString', orderSearcherCriteria.campaignId);
          if (orderSearcherCriteria.customerVehicle)
            params = params.append('searchString', orderSearcherCriteria.customerVehicle);

          if (orderSearcherCriteria.haveInsuranceReference)
            params = params.append('searchInsuranceReference', orderSearcherCriteria.haveInsuranceReference == "on" ? true : false);
          if (orderSearcherCriteria.insuranceReference)
            params = params.append('insuranceReference', orderSearcherCriteria.insuranceReference);
          if (orderSearcherCriteria.haveInsuranceReference)
            params = params.append('searchPlateNumber', orderSearcherCriteria.havePlateNumber == "on" ? true : false);
          if (orderSearcherCriteria.plateNumber)
            params = params.append('plateNumber', orderSearcherCriteria.plateNumber);

          if (orderSearcherCriteria.dates)
            params = params.append('datetime', orderSearcherCriteria.dates);
          if (orderSearcherCriteria.countryCampaignId)
            params = params.append('countryCampaignId', orderSearcherCriteria.countryCampaignId);


          params = params.append('pageSize', String(orderSearcherCriteria.pageSize));
          params = params.append('page', String(orderSearcherCriteria.pageNumber + 1));
          if (orderSearcherCriteria.orderBy)
            params = params.append('orderBy', orderSearcherCriteria.orderBy);

          if (orderSearcherCriteria.orderDirection == "asc") {
            params = params.append('orderByDesc', false);
          }
          else if (orderSearcherCriteria.orderDirection == "desc") {
            params = params.append('orderByDesc', true);
          }
        }
        let url = `${this.ownersUrl}${orderSearcherCriteria.ownerId}/${this.ordersUrl}`;
        return this.http.get<PaginatedOrder>(url, { observe: 'response', params: params })
          .pipe(
            map((paginatedOrder) =>
            ({
              ...paginatedOrder,
              results: paginatedOrder.body?.results.map(order => ({
                ...order
              } as IOrder)),
              currentPage: paginatedOrder.body?.currentPage,
              pageCount: paginatedOrder.body?.pageCount,
              rowCount: paginatedOrder.body?.rowCount,
              linkTemplate: paginatedOrder.body?.linkTemplate,
              firstRowOnPage: paginatedOrder.body?.firstRowOnPage,
              lastRowOnPage: paginatedOrder.body?.lastRowOnPage,
              sort: paginatedOrder.body?.sort
            } as unknown as PaginatedOrder)),
            catchError(err => this.handleHttpErrorDeclarative(err)))
      })
    );

  private orderSummaryTypeSubject = new Subject<OrdersCriteria>();
  orderSummaryTypeAction$ = this.orderSummaryTypeSubject.asObservable();

  ordersSummary$ = this.orderSummaryTypeAction$
    .pipe
    (
      //If we change the criteria, cancel the previous
      switchMap(orderSearcherCriteria => {
        let params = new HttpParams();
        if (orderSearcherCriteria !== undefined) {
          if (orderSearcherCriteria.orderId)
            params = params.append('orderId', orderSearcherCriteria.orderId);

          if (orderSearcherCriteria.countryId)
            params = params.append('countryCountryCodes', orderSearcherCriteria.countryId);
          if (orderSearcherCriteria.marketplaceDelegationId)
            params = params.append('marketplaceDelegationId', orderSearcherCriteria.marketplaceDelegationId);
          if (orderSearcherCriteria.statusList) {
            orderSearcherCriteria.statusList.forEach(element => {
              params = params.append('States', element);
            });
          }
          if (orderSearcherCriteria.dates)
            params = params.append('datetime', orderSearcherCriteria.dates);
          if (orderSearcherCriteria.countryCampaignId)
            params = params.append('countryCampaignId', orderSearcherCriteria.countryCampaignId);

        }
        let url = `${this.ownersUrl}${orderSearcherCriteria.ownerId}/${this.ordersSummaryUrl}`;

        return this.http.get<OrderSummary[]>(url, { params: params })
          .pipe(
            catchError(err => this.handleHttpErrorDeclarative(err))
          );
      })
    );

  getOrder(ownerId: string, id: number): Observable<IOrderViewModel | EntityTrackerError> {
    var productDetailUrlReal = `${this.ownersUrl}${ownerId}/${this.ordersUrl}/${id}`;
    return this.http.get<IOrderViewModel>(productDetailUrlReal)
      .pipe(
        catchError(err => this.handleHttpError(err)))
      ;
  }

  changeMKOrderId(owner: string, orderId: number, omegaId: string, marketplaceId: string): Observable<void | EntityTrackerError> {
    let url = `${this.ownersUrl}${owner}/${this.ordersUrl}/${orderId}/ChangeMKOrderId?omegaId=${omegaId}`;
    const headers = new HttpHeaders({
      "Content-Type": "application/json; charset=utf-8"
    });
    return this.http.post<any>(url, JSON.stringify(marketplaceId), { headers })
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }

  orderDeliveryKmsChange(original: IOrderViewModel): Observable<void | EntityTrackerError> {
    let orderPatch = { ...original };
    let url = `${this.ownersUrl}${original.owner}/${this.ordersUrl}/${original.id}`;
    const headers = new HttpHeaders({
      "Content-Type": "application/json; charset=utf-8"
    });
    return this.http.patch<void>(url, JSON.stringify(orderPatch), { headers })
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }

  patchNewStatus(id: string, data: OrderStatusData): Observable<void | EntityTrackerError> {
    let orderPatch = new OrderPatchDTO();
    
    if (data.newStatusType == OrderStatus.ReturnRequestInformed.Description) {
      orderPatch.returnOutcome = data.returnOutcome;
      orderPatch.kMRunatReturnRequestDay = data.kmrunatReturnRequestDay;
      orderPatch.damageConditions = data.damageConditions;
    }
    if (data.cancelationReason != '' && OrderStatus.New(data.newStatusType)?.IsCanceled) {
      orderPatch.cancelationReason = data.cancelationReason;
    }
    if (data.newStatusType == OrderStatus.Delivered.Description) {
      orderPatch.kMatDelivery = data.kmatDelivery;
    }
    if (data.newStatusType == OrderStatus.DeliveryDateConfirmed.Description) {
      if (data.estimatedDeliveryDate != '') {
        orderPatch.estimatedDeliveryDate = data.estimatedDeliveryDate;
      }
      if (data.vehicleReadinessDate != '') {
        orderPatch.vehicleReadinessDate = data.vehicleReadinessDate;
      }
      orderPatch.iBAN = data.iban;
      orderPatch.contractId = data.contractId;
      orderPatch.numberPlate = data.numberPlate;
    }
    if (data.newStatusType == OrderStatus.CreditRiskInitiated.Description) {
      orderPatch.customerInformation!.email = data.customerEmail;
    }
    if (data.newStatusType == OrderStatus.ReturnRequested.Description) {
      orderPatch.returnReason = data.returnReason;
    }
    if (data.newStatusType == OrderStatus.Validated.Description && data.defaultCountryUri != '') {
      orderPatch.localContractPlatformURL = data.defaultCountryUri;
    }
    let emptyPatch = new OrderPatchDTO();
    orderPatch.orderStatus = data.newStatusType;
    let operations = compare(emptyPatch, orderPatch);
    console.log(operations);
    return this.patchOrder(id, operations);
  }

  private patchOrder(id: string, operations: Operation[]): Observable<void | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.patch<void>(this.patchOrdersUrl + id, operations, { headers })
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }
  criteriaChanged(orderSearcherCriteria: OrdersCriteria): void {
    this.orderSearcherTypeSubject.next(orderSearcherCriteria);
  }
  summaryCriteriaChanged(orderSearcherCriteria: OrdersCriteria): void {
    this.orderSummaryTypeSubject.next(orderSearcherCriteria);
  }

  private stepSubject = new Subject<string>();
  stepAction$ = this.stepSubject.asObservable();
  stepCriteriaChanged(step: string): void {
    this.stepSubject.next(step);
  }

  step$ = this.stepAction$
    .pipe
    (
      switchMap(step => {
        return step
      })
    );

  callSearch(ordersCriteria: OrdersCriteria): Observable<Order | EntityTrackerError> {
    let url = environment.omegaConsoleAPIUrl + "Owners/" + ordersCriteria.ownerId + "/Orders/" + ordersCriteria.orderId;
    return this.http.get<Order>(url)
      .pipe(
        catchError(err => this.handleHttpError(err)))
  }

  private exchangeSecondSearchSubject = new Subject<OrdersCriteria>();
  exchangeSecondSearchAction$ = this.exchangeSecondSearchSubject.asObservable();
  exchangeSecondSearchCriteriaChanged(ordersCriteria: OrdersCriteria): void {
    this.exchangeSecondSearchSubject.next(ordersCriteria);
  }

  exchangeSecondSearch$ = this.exchangeSecondSearchAction$
    .pipe
    (
      switchMap(ordersCriteria => {

        let url = environment.omegaConsoleAPIUrl + "Owners/" + ordersCriteria.ownerId + "/Orders/" + ordersCriteria.orderId + "/marketplaceReference?campaignOmegaId=" + ordersCriteria.campaignId;
        return this.http.get<Order>(url)
          .pipe(
            catchError(err => this.handleHttpErrorDeclarativeNoError(err)))
      })
    );

  exchange(orderExchangeDTO: OrderExchangeDTO): Observable<void | EntityTrackerError> {
    let url = environment.uriOmega + "Orders/" + orderExchangeDTO.omegaId + "/Exchange?countrySource=" + orderExchangeDTO.countrySource;
    const headers = new HttpHeaders({
      "Content-Type": "application/json; charset=utf-8"
    });

    return this.http.post<void>(url, JSON.stringify(orderExchangeDTO), { headers })
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }
}


Esto es lo que tengo:

import { TestBed } from '@angular/core/testing';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { HttpTestingController, TestRequest, provideHttpClientTesting } from '@angular/common/http/testing';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { environment } from 'src/environments/environment';
import { OrderService } from './orders.service';
import { OrderSummary } from './orderSummary';
import { OrdersCriteria } from './order';
import { OrderStatus } from '../enums/enumOrderStatus';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('OrdersService', () => {
  let service: OrderService;
  let httpTestingController: HttpTestingController;
  
  let ordersSummary:OrderSummary[] = [
    {
      orderStatus:'created',
      countrySource:'ES',
      ordersCount:2,
      position:1,
      selected:false
    },
    {
      orderStatus:'created',
      countrySource:'ES',
      ordersCount:4,
      position:2,
      selected:false
    }
  ];
  beforeEach(async () => {
    await TestBed.configureTestingModule({
    imports: [MatDialogModule, FormsModule],
    providers: [OrderService, provideHttpClient(withInterceptorsFromDi()), provideHttpClientTesting()]
})
    .compileComponents();   

    httpTestingController = TestBed.inject(HttpTestingController);
    service=TestBed.inject(OrderService);

  });
  afterEach(async() => {
    httpTestingController.verify();
  });

  it('should return order summary states when call is done', () => {
    service.ordersSummary$.subscribe(
      {
        next : (data) => { 
        expect((<OrderSummary[]>data).length).toBe(ordersSummary.length); 
        expect((<OrderSummary[]>data)[0].orderStatus).toBe(ordersSummary[0].orderStatus); 
        }
    });
    let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == false);
    let onlyStatusNames = status.map(x => (x.Description ));
    let criteria = new OrdersCriteria('ES', 'ES', '', '',
      '','','','','','','','','','','',1, 10, '', '',
      '', '', onlyStatusNames);
    service.summaryCriteriaChanged(criteria);
    let uri:string = `${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES&States=reading-customized-info&States=preprocessed&States=processed&States=validated&States=open&States=creditrisk-initiated&States=in-analysis&States=waiting-for-customer&States=accepted&States=pending-signature&States=signed&States=approved-by-country&States=confirmed-to-customer&States=delivery-date-confirmed&States=delivered&States=cancellation-requested&States=returned&States=error`;
    let req:TestRequest = httpTestingController.expectOne(uri);    
    expect(req.request.method).toEqual('GET');
    req.flush(ordersSummary);
  });

  it('should return orders summary cancellation states when call is done', () => {
    service.ordersSummary$.subscribe(
      {
        next : (data) => { 
        expect((<OrderSummary[]>data).length).toBe(ordersSummary.length); 
        expect((<OrderSummary[]>data)[0].orderStatus).toBe(ordersSummary[0].orderStatus); 
        }
    });
    let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == true);
    let onlyStatusNames = status.map(x => (x.Description ));
    let criteria = new OrdersCriteria('ES', 'ES', '', '',
      '','','','','','','','','','','',1, 10, '', '',
      '', '', onlyStatusNames);
    service.summaryCriteriaChanged(criteria);
    let uri:string = `${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES&States=denied&States=cancelled-after-dispatched&States=return-requested&States=return-request-informed&States=collected&States=refunded&States=rejected-by-marketplace&States=rejected-by-customer&States=rejected-by-time&States=rejected-by-ald&States=rejected-by-no-stock&States=warning-time-is-over`;
    let req:TestRequest = httpTestingController.expectOne(uri);    
    expect(req.request.method).toEqual('GET');
    req.flush(ordersSummary);
  });

  it('should return internal server error when call fails', () => {
    service.ordersSummary$.subscribe(
      {
        next: () => { 
          console.log('Is not called');
          fail('here, why?');
        },
        error: (error) => {
          expect((<EntityTrackerError>error).errorNumber=100);
        }
      });
    let status = OrderStatus.CurrentOrderStatusValues().filter(x => x.IsCanceled == false);
    let onlyStatusNames = status.map(x => (x.Description ));
    let criteria = new OrdersCriteria('ES', 'ES', '', '',
      '','','','','','','','','','','',1, 10, '', '',
      '', '', onlyStatusNames);
    service.summaryCriteriaChanged(criteria);
    let uri:string = `${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES&States=reading-customized-info&States=preprocessed&States=processed&States=validated&States=open&States=creditrisk-initiated&States=in-analysis&States=waiting-for-customer&States=accepted&States=pending-signature&States=signed&States=approved-by-country&States=confirmed-to-customer&States=delivery-date-confirmed&States=delivered&States=cancellation-requested&States=returned&States=error`;
    let req:TestRequest = httpTestingController.expectOne(uri);      
    expect(req.request.method).toEqual('GET');
    req.flush("some error", { status: 500, statusText: "Error" });
  });  
});

