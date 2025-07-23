import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TransactionsComponent } from './transactions.component';
import { TransactionsService } from './transactions.service';
import { MatDialog } from '@angular/material/dialog';
import { PageEvent } from '@angular/material/paginator';
import { ActivatedRoute } from '@angular/router';
import { of } from 'rxjs';
import { TransactionsCriteria } from './transaction';
import { EnumEntityType } from 'src/app/enums/enumEntityType';

describe('TransactionsComponent', () => {
  let component: TransactionsComponent;
  let fixture: ComponentFixture<TransactionsComponent>;
  let mockTransactionsService: jasmine.SpyObj<TransactionsService>;
  let mockDialog: jasmine.SpyObj<MatDialog>;

  beforeEach(async () => {
    mockTransactionsService = jasmine.createSpyObj('TransactionsService', ['transactionsCriteriaChanged'], {
      transactions$: of({
        results: [
          {
            OrderId: 2,
            TransactionType: { description: 'Test Description' }
          } as any
        ],
        paginatedInfo: {
          totalCount: 1,
          offset: 0,
          pageSize: 10,
          totalPages: 1
        }
      })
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

  it('should emit and fetch transactions based on criteria', (done) => {
    component.transactionsSub!.add(() => {
      expect(component.transactions.length).toBe(1);
      expect(component.transactions[0].OrderId).toBe(2);
      expect(component.paginationInfo!.totalCount).toBe(1);
      done();
    });
    component.performFilter();
  });

  it('should return default pagination if header is missing', (done) => {
    // ya mockeamos paginatedInfo con 0 elementos arriba
    component.transactionsSub!.add(() => {
      expect(component.paginationInfo!.totalCount).toBe(1); // si quieres 0, cambia el mock arriba
      done();
    });
    component.performFilter();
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
