import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TransactionsComponent } from './transactions.component';
import { TransactionsService } from './transactions.service';
import { ActivatedRoute } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { PageEvent } from '@angular/material/paginator';
import { TransactionsCriteria } from './transaction';
import { EnumEntityType } from 'src/app/enums/enumEntityType';

describe('TransactionsComponent', () => {
  let component: TransactionsComponent;
  let fixture: ComponentFixture<TransactionsComponent>;
  let mockTransactionsService: any;
  let mockDialog: any;
  let mockActivatedRoute: any;

  beforeEach(async () => {
    mockTransactionsService = {
      transactions$: of({ results: [], paginatedInfo: {} }),
      transactionsCriteriaChanged: jasmine.createSpy('transactionsCriteriaChanged')
    };

    mockDialog = {
      open: jasmine.createSpy('open')
    };

    mockActivatedRoute = {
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
    };

    await TestBed.configureTestingModule({
      declarations: [TransactionsComponent],
      providers: [
        { provide: TransactionsService, useValue: mockTransactionsService },
        { provide: ActivatedRoute, useValue: mockActivatedRoute },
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
    component.openDialog('Test message');
    expect(mockDialog.open).toHaveBeenCalled();
  });
});
