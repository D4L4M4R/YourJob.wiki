import { PaginationInfoAPIHeader } from "src/app/core/common";
import { ICustomer } from "src/app/model/customer";

export interface PaginatedTransaction {
    results: ITransaction[];
    paginatedInfo: PaginationInfoAPIHeader;
  }
export interface PagedResultTransaction{
    results : ITransaction[];
}
export interface ITransaction {
    Id: number | null;
    OmegaId: string;
    AmazonBillingAgreementId: string;
    CountryTransactionId: string;
    AmazonTransactionId: string;
    AmazonBillingAgreementStatus: string;
    AmazonBillingAgreementReasonCode: string;
    AmazonBillingAgreementReasonDescription: string;
    OrderOmegaId: string;
    OrderCountrySource: string;
    OrderId: number | null;
    TransactionTypeId: number | null;
    TransactionType: ITransactionType;
    Amount: number | null;
    TransactionNote: string;
    TransactionDate: string | null;
    Status: string;
    ReasonCode: string;
    ReasonDescription: string;
    FromTransactionOmegaId: string;
    CampaignCountryId: string;
    CampaignName: string;
    CustomerName: string;
    CampaignId: number | null;
    Customer: ICustomer;
}
export interface ITransactionType {
    code: number | null;
    description: string;
}

export class TransactionsCriteria {
    entityType!: string;
    orderId!: number;
    owner!: string;
    elementsNumber!: number;
    offset!: number;

    constructor(entityType: string, orderId: number, owner: string, elementsNumber: number, offset: number) {
        this.entityType = entityType;
        this.orderId = orderId;
        this.elementsNumber = elementsNumber;
        this.offset = offset;
        this.owner = owner;
    }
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
