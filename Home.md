import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { TransactionsService } from './transactions.service';
import { environment } from 'src/environments/environment';
import { TransactionsCriteria, PagedResultTransaction } from './transaction';

describe('TransactionsService', () => {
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

    const url = `${environment.omegaConsoleAPIUrl}Owners/${criteria.owner}/Transactions?orderId=${criteria.orderId}&offset=${criteria.offset}&elementsNumber=${criteria.elementsNumber}`;
    const req = httpMock.expectOne(url);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse, { headers: mockPaginationHeader });
  });

  it('should return default pagination if header is missing', (done) => {
    const criteria: TransactionsCriteria = {
      owner: 'owner2',
      orderId: 2,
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

    const url = `${environment.omegaConsoleAPIUrl}Owners/${criteria.owner}/Transactions?orderId=${criteria.orderId}&offset=${criteria.offset}&elementsNumber=${criteria.elementsNumber}`;
    const req = httpMock.expectOne(url);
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

    service.transactions$.subscribe({
      next: () => fail('Should have failed'),
      error: () => {
        // No spyOn necesario, solo comprobar que se ha lanzado error
        done();
      }
    });

    service.transactionsCriteriaChanged(criteria);

    const url = `${environment.omegaConsoleAPIUrl}Owners/${criteria.owner}/Transactions?orderId=${criteria.orderId}&offset=${criteria.offset}&elementsNumber=${criteria.elementsNumber}`;
    const req = httpMock.expectOne(url);
    expect(req.request.method).toBe('GET');
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});
