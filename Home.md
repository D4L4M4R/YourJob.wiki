

De aquí necesito cubrir el 80%:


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


Y tengo esto:

import { OrderService } from './orders.service';
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { OrderStatus } from '../enums/enumOrderStatus';
import { OrderStatusData } from './orderDetail/changeStatus/changeOrderStatusData';
import { environment } from 'src/environments/environment';

describe('OrderService patchNewStatus cases', () => {
  let service: OrderService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [OrderService]
    });

    service = TestBed.inject(OrderService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should send correct patch for Delivered status', () => {
    const data = new OrderStatusData(OrderStatus.Delivered.Description, '', '', '12345');

    service.patchNewStatus('OID1', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID1`);
    expect(req.request.method).toBe('PATCH');

    const patch = req.request.body;
    expect(patch.some((p: any) => p.path === '/kMatDelivery')).toBeTrue();
    expect(patch.some((p: any) => p.path === '/orderStatus')).toBeTrue();
    req.flush({});
  });

  it('should send correct patch for ReturnRequestInformed status', () => {
    const data = new OrderStatusData(
      OrderStatus.ReturnRequestInformed.Description,
      '', '', '', '', '', '', '', '', '',
      '', '', '45678', 'Scratches'
    );
    data.returnOutcome = 'Approved';

    service.patchNewStatus('OID2', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID2`);
    expect(req.request.method).toBe('PATCH');

    const patch = req.request.body;
    expect(patch.find((p: any) => p.path === '/returnOutcome').value).toBe('Approved');
    expect(patch.find((p: any) => p.path === '/kMRunatReturnRequestDay').value).toBe('45678');
    expect(patch.find((p: any) => p.path === '/damageConditions').value).toBe('Scratches');
    req.flush({});
  });

  it('should send correct patch for DeliveryDateConfirmed status', () => {
    const data = new OrderStatusData(OrderStatus.DeliveryDateConfirmed.Description);
    data.estimatedDeliveryDate = '2025-12-25';
    data.vehicleReadinessDate = '2025-12-31';
    data.iban = 'ES9820385778983000760236';
    data.contractId = 'C1234';
    data.numberPlate = '1234ABC';

    service.patchNewStatus('OID3', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID3`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/estimatedDeliveryDate')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/vehicleReadinessDate')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/iBAN')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/contractId')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/numberPlate')).toBeTruthy();
    req.flush({});
  });

  it('should send correct patch for CreditRiskInitiated status with email', () => {
    const data = new OrderStatusData(OrderStatus.CreditRiskInitiated.Description, 'client@email.com');

    service.patchNewStatus('OID4', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID4`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/customerInformation/email').value).toBe('client@email.com');
    req.flush({});
  });

  it('should send correct patch for Validated status with defaultCountryUri', () => {
    const data = new OrderStatusData(OrderStatus.Validated.Description);
    data.defaultCountryUri = 'https://country-uri';

    service.patchNewStatus('OID5', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID5`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/localContractPlatformURL').value).toBe('https://country-uri');
    req.flush({});
  });

  it('should send correct patch for ReturnRequested status with reason', () => {
    const data = new OrderStatusData(OrderStatus.ReturnRequested.Description);
    data.returnReason = 'Cliente equivocado';

    service.patchNewStatus('OID6', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID6`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/returnReason').value).toBe('Cliente equivocado');
    req.flush({});
  });

  it('should send cancelationReason if IsCanceled is true', () => {
    const data = new OrderStatusData(OrderStatus.RejectedbyCustomer.Description);
    data.cancelationReason = 'El cliente no lo quería';

    service.patchNewStatus('OID7', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID7`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/cancelationReason').value).toBe('El cliente no lo quería');
    req.flush({});
  });
});


Hazme tests del switchMap de ordersSummary$ y del switchMap de orders$ 