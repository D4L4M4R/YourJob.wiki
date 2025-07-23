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
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';

describe('TransactionsComponent', () => {
  let component: TransactionsComponent;
  let fixture: ComponentFixture<TransactionsComponent>;
  let mockTransactionsService: jasmine.SpyObj<TransactionsService>;
  let mockDialog: jasmine.SpyObj<MatDialog>;

  const mockPaginatedTransaction: PaginatedTransaction = {
    results: [],
    paginatedInfo: {
      totalCount: 0,
      offset: 0,
      pageSize: 10,
      totalPages: 0,
      currentPage: 0,
      hasNext: false,
      hasPrevious: false,
      firstElement: 0,
      lastElement: 0,
      totalElements: 0
    } as PaginationInfoAPIHeader
  };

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

  it('should update criteria and call performFilter on onPaginateChange()', () => {
    component.criteria = new TransactionsCriteria(
      EnumEntityType.Order.toString(), 123, 'OWNER', 10, 0
    );

    const pageEvent: PageEvent = { pageIndex: 1, pageSize: 25, length: 100 };
    component.onPaginateChange(pageEvent);

    expect(component.offset).toBe(25);
    expect(component.elementsNumber).toBe(25);
    expect(component.criteria.offset).toBe(25);
    expect(component.criteria.elementsNumber).toBe(25);
    expect(mockTransactionsService.transactionsCriteriaChanged).toHaveBeenCalledWith(component.criteria);
  });

  it('should open dialog with message in openDialog()', () => {
    const message = 'This is a test message';
    component.openDialog(message);
    expect(mockDialog.open).toHaveBeenCalledWith(SimpleDialogComponent, {
      data: message
    });
  });
});
