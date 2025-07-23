import { HttpClient } from "@angular/common/http";
import { catchError, switchMap, Subject, map } from "rxjs";
import { Injectable } from "@angular/core";
import { environment } from "src/environments/environment";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { PaginatedTransaction, ITransaction, TransactionsCriteria, PagedResultTransaction } from "./transaction";

@Injectable({
  providedIn: 'root'
})

export class TransactionsService extends OmegaServiceBase {

  constructor(private http: HttpClient) {
    super();
  }

  private transactionsSubject = new Subject<TransactionsCriteria>();
  transactionsAction$ = this.transactionsSubject.asObservable();
  transactionsCriteriaChanged(transactionsCriteria: TransactionsCriteria): void {
    this.transactionsSubject.next(transactionsCriteria);
  }

  transactions$ = this.transactionsAction$
    .pipe
    (
      switchMap(transactionsCriteria => {
        let path = environment.omegaConsoleAPIUrl + "Owners/"+transactionsCriteria.owner+"/Transactions?orderId=" + transactionsCriteria.orderId + 
          "&offset=" + transactionsCriteria.offset + "&elementsNumber=" + transactionsCriteria.elementsNumber;
        return this.http.get<PagedResultTransaction>(path, { observe: 'response'})
          .pipe(
            map(response => (
              {
                paginatedInfo: response.headers.get('X-Pagination') !== null && response.headers.get('X-Pagination') !== '' ? JSON.parse(response.headers.get('X-Pagination')!) : { pageSize: 10, totalCount: 0, totalPages: 0 },
                results: response.body?.results.map(transaction => ({
                  ...transaction
                } as ITransaction))
              }) as PaginatedTransaction),
            catchError(err => this.handleHttpErrorDeclarative(err)))
      })
    );
}















import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TransactionsComponent } from './transactions.component';
import { TransactionsService } from './transactions.service';
import { ActivatedRoute } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { PageEvent } from '@angular/material/paginator';
import { TransactionsCriteria, PaginatedTransaction } from './transaction';
import { EnumEntityType } from 'src/app/enums/enumEntityType';
import { PaginationInfoAPIHeader } from 'src/app/core/common';

describe('TransactionsComponent', () => {
  let component: TransactionsComponent;
  let fixture: ComponentFixture<TransactionsComponent>;
  let mockTransactionsService: jasmine.SpyObj<TransactionsService>;
  let mockDialog: jasmine.SpyObj<MatDialog>;



  beforeEach(async () => {
    mockTransactionsService = jasmine.createSpyObj('TransactionsService', ['transactionsCriteriaChanged']);
    mockTransactionsService.transactions$ = of(mockPaginatedTransaction);

    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);

    await TestBed.configureTestingModule({
      declarations: [TransactionsComponent],
      providers: [
        { provide: TransactionsService, useValue: mockTransactionsService },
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
        },
        { provide: MatDialog, useValue: mockDialog }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(TransactionsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

});
