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
      { OrderId: 2, amount: 100, date: new Date().toISOString() } as any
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
      orderId: 'order123',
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
      orderId: 'order999',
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
      orderId: 'orderErr',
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
