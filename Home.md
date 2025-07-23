Ahora mismo mis tests están así:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { TransactionsService } from './transactions.service';
import { environment } from 'src/environments/environment';
import { TransactionsCriteria, PagedResultTransaction } from './transaction';
import { MatDialog } from '@angular/material/dialog';
import { PageEvent } from '@angular/material/paginator';
import { ActivatedRoute } from '@angular/router';
import { of } from 'rxjs';
import { TransactionsComponent } from './transactions.component';
import { EnumEntityType } from 'src/app/enums/enumEntityType';

fdescribe('TransactionsService', () => {
  //let service: TransactionsService;
  let httpMock: HttpTestingController;

  const mockResponse: PagedResultTransaction = {
    results: [
      { orderId: 2, amount: 100, date: new Date().toISOString() } as any
    ]
  };

  const mockPaginationHeader = {
    'X-Pagination': JSON.stringify({
      pageSize: 10,
      totalCount: 1,
      totalPages: 1
    })
  };

  let component: TransactionsComponent;
  let fixture: ComponentFixture<TransactionsComponent>;
  let mockTransactionsService: jasmine.SpyObj<TransactionsService>;
  let mockDialog: jasmine.SpyObj<MatDialog>;

  beforeEach(async () => {
    mockTransactionsService = jasmine.createSpyObj('TransactionsService', ['transactionsCriteriaChanged'], {
      transactions$: of({ results: [], paginatedInfo: { totalCount: 0, offset: 0, pageSize: 10, totalPages: 0 } })
    });

    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);

    await TestBed.configureTestingModule({
      declarations: [TransactionsComponent],
      imports: [HttpClientTestingModule],
      providers: [
        { provide: TransactionsService, useValue: mockTransactionsService },
        { provide: MatDialog, useValue: mockDialog },
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              data: of({
                orderDataResolver: {
                  orderDetail: {
                    id: 123,
                    owner: 'OWNER'
                  }
                }
              })
            }
          }
        }
      ]
    }).compileComponents();

    httpMock = TestBed.inject(HttpTestingController);
    fixture = TestBed.createComponent(TransactionsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should emit and fetch transactions based on criteria', (done) => {
    const criteria: TransactionsCriteria = {
      owner: 'owner1',
      orderId: 2,
      offset: 0,
      elementsNumber: 10,
      entityType: ''
    };

    mockTransactionsService.transactions$.subscribe((result) => {
      expect(result.results.length).toBe(1);
      expect(result.results[0].OrderId).toBe(2);
      expect(result.paginatedInfo.totalCount).toBe(1);
      done();
    });

    mockTransactionsService.transactionsCriteriaChanged(criteria);

    const url = `${environment.omegaConsoleAPIUrl}Owners/${criteria.owner}/Transactions?orderId=${criteria.orderId}&offset=${criteria.offset}&elementsNumber=${criteria.elementsNumber}`;
    const req = httpMock.expectOne(url);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse, { headers: mockPaginationHeader });
  });

  it('should return default pagination if header is missing', (done) => {
    const criteria = new TransactionsCriteria(
      EnumEntityType.Order.toString(),
      2,
      'owner2',
      5,
      2);

    mockTransactionsService.transactions$.subscribe((result) => {
      expect(result.paginatedInfo.totalCount).toBe(0);
      expect(result.paginatedInfo.pageSize).toBe(10);
      done();
    });

    mockTransactionsService.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner2/Transactions?orderId=${criteria.orderId}&offset=${criteria.offset}&elementsNumber=${criteria.elementsNumber}`);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse, { headers: {} });
  });

  it('should handle HTTP error', (done) => {
    const criteria: TransactionsCriteria = {
      owner: 'ownerError',
      orderId: 999,
      offset: 0,
      elementsNumber: 5,
      entityType: ''
    };

    mockTransactionsService.transactions$.subscribe({
      next: () => fail('Should have failed'),
      error: (err) => {
        expect(err).toBeDefined();
        done();
      }
    });

    mockTransactionsService.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ownerError/Transactions?orderId=${criteria.orderId}&offset=${criteria.offset}&elementsNumber=${criteria.elementsNumber}`);
    expect(req.request.method).toBe('GET');
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });

  it('should call transactionsCriteriaChanged when onPaginateChange is called', () => {
    component.criteria = new TransactionsCriteria('Order', 123, 'OWNER', 10, 0);
    const pageEvent: PageEvent = { pageIndex: 1, pageSize: 20, length: 100 };

    component.onPaginateChange(pageEvent);

    expect(component.offset).toBe(20);
    expect(component.elementsNumber).toBe(20);
    expect(component.criteria.offset).toBe(20);
    expect(component.criteria.elementsNumber).toBe(20);
    expect(mockTransactionsService.transactionsCriteriaChanged).toHaveBeenCalledWith(component.criteria);
  });

  it('should open dialog with the correct message', () => {
    const message = 'Test message';
    component.openDialog(message);
    expect(mockDialog.open).toHaveBeenCalledWith(jasmine.any(Function), { data: message });
  });
});


Pero no consigo quitar estos mensajes de error:

[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should return default pagination if header is missing](http://localhost:9876/context.html?spec=TransactionsService%20should%20return%20default%20pagination%20if%20header%20is%20missing)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/owner2/Transactions?orderId=2&offset=2&elementsNumber=5", found none.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:113:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should return default pagination if header is missing](http://localhost:9876/context.html?spec=TransactionsService%20should%20return%20default%20pagination%20if%20header%20is%20missing)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/owner2/Transactions?orderId=2&offset=2&elementsNumber=5", found none.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:113:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should emit and fetch transactions based on criteria](http://localhost:9876/context.html?spec=TransactionsService%20should%20emit%20and%20fetch%20transactions%20based%20on%20criteria)
Expected 0 to be 1.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:83:37)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/owner1/Transactions?orderId=2&offset=0&elementsNumber=10", found none.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:92:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService) > [should handle HTTP error](http://localhost:9876/context.html?spec=TransactionsService%20should%20handle%20HTTP%20error)
Failed: Should have failed
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:128:19)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)
    at SafeSubscriber.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:31:18)
Error: Expected one matching request for criteria "Match URL: http://localhost:8090/Owners/ownerError/Transactions?orderId=999&offset=0&elementsNumber=5", found none.
    at HttpClientTestingBackend.expectOne (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/common/fesm2022/http/testing.mjs:270:19)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:137:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:213:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:231:32)
    at <Jasmine>
[TransactionsService](http://localhost:9876/context.html?spec=TransactionsService)
TypeError: Cannot read properties of undefined (reading 'OrderId')
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:84:32)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)
    at SafeSubscriber.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:31:18)
    at Observable._subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:51:24)
    at Observable._trySubscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:37:25)
    at cb (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:31:30)
    at errorContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/errorContext.js:19:9)
    at Observable.subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:22:21)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderDetail/transactions/transactions.service.spec.ts:82:43)