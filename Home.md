import { TestBed } from '@angular/core/testing';
import { TransactionsService } from './transactions.service';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { TransactionsCriteria } from './transaction';
import { environment } from 'src/environments/environment';

describe('TransactionsService', () => {
  let service: TransactionsService;
  let httpMock: HttpTestingController;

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

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should emit and fetch transactions based on criteria', (done) => {
    const criteria: TransactionsCriteria = {
      owner: 'owner1',
      orderId: 'order123',
      offset: 0,
      elementsNumber: 10
    };

    const mockResponse = {
      results: [
        {
          id: 'txn1',
          date: '2023-01-01',
          amount: 100
        }
      ]
    };

    const mockPaginationHeader = {
      'X-Pagination': JSON.stringify({
        pageSize: 10,
        totalCount: 1,
        totalPages: 1
      })
    };

    service.transactions$.subscribe((result) => {
      expect(result.results.length).toBe(1);
      expect(result.results[0].id).toBe('txn1');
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
      elementsNumber: 5
    };

    const mockResponse = {
      results: []
    };

    service.transactions$.subscribe((result) => {
      expect(result.paginatedInfo.totalCount).toBe(0);
      expect(result.results.length).toBe(0);
      done();
    });

    service.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner2/Transactions?orderId=order999&offset=0&elementsNumber=5`);
    req.flush(mockResponse, { headers: {} });
  });

  it('should handle HTTP error', (done) => {
    const criteria: TransactionsCriteria = {
      owner: 'ownerError',
      orderId: 'orderErr',
      offset: 0,
      elementsNumber: 5
    };

    spyOn<any>(service, 'handleHttpErrorDeclarative').and.callFake((error) => {
      expect(error.status).toBe(500);
      done();
      return [];
    });

    service.transactions$.subscribe({
      next: () => {},
      error: () => {}
    });

    service.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ownerError/Transactions?orderId=orderErr&offset=0&elementsNumber=5`);
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});
