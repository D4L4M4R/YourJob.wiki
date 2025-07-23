import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TransactionsComponent } from './transactions.component';
import { TransactionsService } from './transactions.service';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { ActivatedRoute } from '@angular/router';
import { PageEvent } from '@angular/material/paginator';
import { TransactionsCriteria } from './transaction';

describe('TransactionsComponent', () => {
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

    fixture = TestBed.createComponent(TransactionsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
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
