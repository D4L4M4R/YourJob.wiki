Lo tengo así:

import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { TransactionsService } from './transactions.service';
import { environment } from 'src/environments/environment';
import { TransactionsCriteria, PagedResultTransaction } from './transaction';

fdescribe('TransactionsService', () => {
  let service: TransactionsService;
  let httpMock: HttpTestingController;

  const mockResponse: PagedResultTransaction = {
    results: [
      { id: 'txn1', amount: 100, date: new Date().toISOString() } as any
    ]
  };

  const mockPaginationHeader = {
    'X-Pagination': JSON.stringify({
      pageSize: 10,
      totalCount: 1,
      totalPages: 1
    })
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [TransactionsService]
    });

    service = TestBed.inject(TransactionsService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should emit and fetch transactions based on criteria', (done) => {
    const criteria: TransactionsCriteria = {
        owner: 'owner1',
        orderId: 2,
        offset: 0,
        elementsNumber: 10,
        entityType: ''
    };

    service.transactions$.subscribe((result) => {
      expect(result.results.length).toBe(1);
      expect(result.results[0].OrderId).toBe(2);
      expect(result.paginatedInfo.totalCount).toBe(1);
      done();
    });

    service.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner1/Transactions?orderId=order123&offset=0&elementsNumber=10`);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse, {
      headers: mockPaginationHeader
    });
  });

  it('should return default pagination if header is missing', (done) => {
    const criteria: TransactionsCriteria = {
        owner: 'owner2',
        orderId: 1,
        offset: 0,
        elementsNumber: 5,
        entityType: ''
    };

    service.transactions$.subscribe((result) => {
      expect(result.paginatedInfo.totalCount).toBe(0);
      expect(result.paginatedInfo.pageSize).toBe(10);
      done();
    });

    service.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner2/Transactions?orderId=order999&offset=0&elementsNumber=5`);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse, { headers: {} });
  });

  it('should handle HTTP error', (done) => {
    const criteria: TransactionsCriteria = {
        owner: 'ownerError',
        orderId: 1,
        offset: 0,
        elementsNumber: 5,
        entityType: ''
    };

    spyOn(service as any, 'handleHttpErrorDeclarative').and.callThrough();

    service.transactions$.subscribe({
      next: () => fail('Should have thrown error'),
      error: (err) => {
        expect((service as any).handleHttpErrorDeclarative).toHaveBeenCalled();
        done();
      }
    });

    service.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ownerError/Transactions?orderId=orderErr&offset=0&elementsNumber=5`);
    expect(req.request.method).toBe('GET');
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});


y me dice esto:

[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should handle HTTP error](http://localhost:9876/context.html?spec=TransactionsService%20should%20handle%20HTTP%20error)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/ownerError/Transactions?orderId=orderErr&offset=0&elementsNumber=5", found none. Requests received are: GET http://localhost:8090/Owners/ownerError/Transactions?orderId=1&offset=0&elementsNumber=5.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:107:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
Error: Expected no open requests, found 1: GET http://localhost:8090/Owners/ownerError/Transactions?orderId=1&offset=0&elementsNumber=5
    at HttpClientTestingBackend.verify (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:298:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:36:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should emit and fetch transactions based on criteria](http://localhost:9876/context.html?spec=TransactionsService%20should%20emit%20and%20fetch%20transactions%20based%20on%20criteria)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/owner1/Transactions?orderId=order123&offset=0&elementsNumber=10", found none. Requests received are: GET http://localhost:8090/Owners/owner1/Transactions?orderId=2&offset=0&elementsNumber=10.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:57:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
Error: Expected no open requests, found 1: GET http://localhost:8090/Owners/owner1/Transactions?orderId=2&offset=0&elementsNumber=10
    at HttpClientTestingBackend.verify (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:298:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:36:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should return default pagination if header is missing](http://localhost:9876/context.html?spec=TransactionsService%20should%20return%20default%20pagination%20if%20header%20is%20missing)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/owner2/Transactions?orderId=order999&offset=0&elementsNumber=5", found none. Requests received are: GET http://localhost:8090/Owners/owner2/Transactions?orderId=1&offset=0&elementsNumber=5.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:81:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
Error: Expected no open requests, found 1: GET http://localhost:8090/Owners/owner2/Transactions?orderId=1&offset=0&elementsNumber=5
    at HttpClientTestingBackend.verify (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:298:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:36:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>