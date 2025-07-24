Tengo esto:

import { OrderService } from './orders.service';
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { OrderStatus } from '../enums/enumOrderStatus';
import { OrderStatusData } from './orderDetail/changeStatus/changeOrderStatusData';
import { environment } from 'src/environments/environment';
import { OrdersCriteria, PaginatedOrder } from './order';
import { OrderSummary } from './orderSummary';

fdescribe('OrderService patchNewStatus cases', () => {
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

  it('should return orders from API when criteria is emitted', () => {
    const mockResponse: PaginatedOrder = {
      results: [{
        id: 1, omegaId: 'O123',
        owner: '',
        numberPlate: '',
        marketplace: '',
        mkOrderId: '',
        mkItemOrderId: '',
        orderStatus: '',
        cancelationReason: '',
        insuranceReference: '',
        orderHeaderPurchaseDate: '',
        orderHeaderTimeAgoPurchaseDate: '',
        countryValidationDate: '',
        alert: false,
        timeAgoValidationDate: '',
        orderHeaderLastUpdateDate: '',
        lastUpdateOmega: '',
        previousOrderStatus: '',
        orderPricingInfo: {
          price: 1,
          yearKms: 1000,
          termInMonths: 12,
          monthFee: 123,
          currency: '€'
        },
        customer: {
          Id: 0,
          AddressLine1: '',
          AddressLine2: '',
          AddressLine3: '',
          BuyerName: '',
          BuyerGivenName: '',
          BuyerMiddleName: '',
          BuyerSurname1: '',
          BuyerSurname2: '',
          Name: '',
          GivenName: '',
          MiddleName: '',
          Surname1: '',
          Surname2: '',
          Phone: '',
          City: '',
          CountryCode: '',
          District: '',
          County: '',
          PostalCode: '',
          StateOrRegion: '',
          AddressType: '',
          Email: '',
          IdCard: '',
          Gender: '',
          Nationality: '',
          Province: '',
          Occupation: '',
          StreetName: '',
          StreetType: '',
          BirthDate: ''
        },
        campaignInfo: {
          campaignCountryId: '',
          campaignParentBrandModel: '',
          campaignGroupEngineType: '',
          campaignGroupConfiguration: '',
          campaignOmegaId: '',
          campaignName: ''
        }
      }],
      currentPage: 1,
      pageCount: 1,
      rowCount: 1,
      linkTemplate: '',
      firstRowOnPage: 1,
      lastRowOnPage: 1,
      sort: '',
      pageSize: 0
    };

    service.orders$.subscribe(res => {
      expect(res.results.length).toBe(1);
      expect(res.results[0].omegaId).toBe('O123');
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    criteria.pageNumber = 0;
    criteria.pageSize = 10;
    criteria.orderId = '123';
    service.criteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/Orders?orderId=123&pageSize=10&page=1`);
    expect(req.request.method).toBe('GET');
    req.flush({ ...mockResponse });
  });

  it('should handle HTTP error in orders$ stream', () => {
    service.orders$.subscribe({
      next: () => fail('Should not emit next'),
      error: (error) => expect(error).toBeTruthy()
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    criteria.pageNumber = 0;
    criteria.pageSize = 10;
    criteria.orderId = '123';
    service.criteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/Orders?orderId=123&pageSize=10&page=1`);
    req.flush('Error loading orders', { status: 500, statusText: 'Internal Server Error' });
  });

  it('should return order summary from API when criteria is emitted', () => {
    const mockSummary: OrderSummary[] = [
      { orderStatus: 'created', countrySource: 'ES', ordersCount: 2, position: 1, selected: false }
    ];

    service.ordersSummary$.subscribe(summary => {
      expect(summary.length).toBe(1);
      expect(summary[0].orderStatus).toBe('created');
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    service.summaryCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES`);
    expect(req.request.method).toBe('GET');
    req.flush(mockSummary);
  });

  it('should handle HTTP error in ordersSummary$ stream', () => {
    service.ordersSummary$.subscribe({
      next: () => fail('Should not emit next'),
      error: (error) => expect(error).toBeTruthy()
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    service.summaryCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES`);
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});

Y estos errores:

[OrderService patchNewStatus cases](http://localhost:9876/context.html?spec=OrderService%20patchNewStatus%20cases) > [should handle HTTP error in orders$ stream](http://localhost:9876/context.html?spec=OrderService%20patchNewStatus%20cases%20should%20handle%20HTTP%20error%20in%20orders%24%20stream)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/ES/Orders?orderId=123&pageSize=10&page=1", found none. Requests received are: GET http://localhost:8090/Owners/ES/Orders?orderId=123&countryCountryCodes=ES&pageSize=10&page=1.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orders.service.spec.ts:234:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
Error: Expected no open requests, found 1: GET http://localhost:8090/Owners/ES/Orders?orderId=123&countryCountryCodes=ES&pageSize=10&page=1
    at HttpClientTestingBackend.verify (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:298:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orders.service.spec.ts:25:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[OrderService patchNewStatus cases](http://localhost:9876/context.html?spec=OrderService%20patchNewStatus%20cases) > [should return orders from API when criteria is emitted](http://localhost:9876/context.html?spec=OrderService%20patchNewStatus%20cases%20should%20return%20orders%20from%20API%20when%20criteria%20is%20emitted)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/ES/Orders?orderId=123&pageSize=10&page=1", found none. Requests received are: GET http://localhost:8090/Owners/ES/Orders?orderId=123&countryCountryCodes=ES&pageSize=10&page=1.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orders.service.spec.ts:217:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
Error: Expected no open requests, found 1: GET http://localhost:8090/Owners/ES/Orders?orderId=123&countryCountryCodes=ES&pageSize=10&page=1
    at HttpClientTestingBackend.verify (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:298:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orders.service.spec.ts:25:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>