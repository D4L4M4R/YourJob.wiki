Ahora de este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { PageEvent } from '@angular/material/paginator';
import { ActivatedRoute } from '@angular/router';
import { Subscription } from 'rxjs';
import { PaginationInfoAPIHeader } from 'src/app/core/common';
import { EnumEntityType } from 'src/app/enums/enumEntityType';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { ITransaction, TransactionsCriteria } from './transaction';
import { TransactionsService } from './transactions.service';


@Component({
  templateUrl: './transactions.component.html',
})

export class TransactionsComponent implements OnInit, OnDestroy {

  transactions: ITransaction[] = [];
  paginationInfo: PaginationInfoAPIHeader|undefined;
  entityTypes = EnumEntityType;
  transactionsSub: Subscription|undefined;
  parentSub: Subscription|undefined;

  pageEvent: PageEvent | undefined;
  elementsNumber: number = 10;
  offset: number = 0;
  criteria: TransactionsCriteria | undefined;

  constructor(private transactionsService: TransactionsService,
    private route: ActivatedRoute,
    public dialog: MatDialog) { }

  ngOnInit(): void {

    this.parentSub = this.route!.parent!.data.subscribe(data => {
      if(data['orderDataResolver'])
      {
        let orderDetail = data['orderDataResolver'].orderDetail;
        this.criteria = new TransactionsCriteria(this.entityTypes.Order.toString(), orderDetail.id, 
          orderDetail.owner, this.elementsNumber, this.offset);
      }
    });

    this.transactionsSub = this.transactionsService.transactions$.subscribe(
      {
        next: (transactions) => {
          this.transactions = transactions.results;
          this.paginationInfo = transactions.paginatedInfo;
        },
        error: (error) => console.log(error)
      });

    this.performFilter();
  }

  performFilter() {
    this.transactionsService.transactionsCriteriaChanged(this.criteria!);
  }

  onPaginateChange(event: PageEvent) {
    this.elementsNumber = event.pageSize;

    if (event.pageIndex == 0)
      this.offset = 0;
    else
      this.offset = +event.pageIndex * this.elementsNumber;

    this.criteria!.offset = this.offset;
    this.criteria!.elementsNumber = this.elementsNumber;
    this.performFilter();
  }

  openDialog(message: string): void {
    this.dialog.open(SimpleDialogComponent, {
      data: message
    });
  }

  ngOnDestroy(): void {
    if (this.transactionsSub)
      this.transactionsSub.unsubscribe();
    if (this.parentSub)
      this.parentSub.unsubscribe();
  }
}

necesito tests para los métodos onPaginateChange y openDialog

ya tengo esto:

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

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner1/Transactions?orderId=${criteria.orderId}&offset=0&elementsNumber=10`);
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse, {
      headers: mockPaginationHeader
    });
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

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/owner2/Transactions?orderId=${criteria.orderId}&offset=0&elementsNumber=5`);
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
      error: () => {
        expect((service as any).handleHttpErrorDeclarative).toHaveBeenCalled();
        done();
      }
    });

    service.transactionsCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ownerError/Transactions?orderId=${criteria.orderId}&offset=0&elementsNumber=5`);
    expect(req.request.method).toBe('GET');
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});
