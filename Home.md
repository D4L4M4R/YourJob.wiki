import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DialogPricingListComponent } from './dialogPricingList.component';
import { MAT_DIALOG_DATA, MatDialog } from '@angular/material/dialog';
import { PricingsForGridVM, PricingVM } from './Pricing';
import { PricingListService } from './pricingList.service';

describe('DialogPricingListComponent', () => {
  let component: DialogPricingListComponent;
  let fixture: ComponentFixture<DialogPricingListComponent>;
  let mockDialog: jasmine.SpyObj<MatDialog>;
  let mockService: jasmine.SpyObj<PricingListService>;

  const mockData: PricingsForGridVM = {
    Id: 123,
    Pricings: [
      {
        PricingId: '1',
        FinanceMode: 'leasing',
        Calendar: '24 month',
        DownPayment: 1000,
        Price: '+100 €',
        YearKms: 15000,
        PriceMonth: '200€',
        Car: 'test',
        Flag: 'flag',
      } as PricingVM,
      {
        PricingId: '2',
        FinanceMode: 'cash',
        Calendar: '12 month',
        DownPayment: 500,
        Price: '+50 €',
        YearKms: 10000,
        PriceMonth: '150€',
        Car: 'test',
        Flag: 'flag',
      } as PricingVM
    ]
  };

  beforeEach(async () => {
    mockDialog = jasmine.createSpyObj('MatDialog', ['open', 'close']);
    mockService = jasmine.createSpyObj('PricingListService', ['criteriaChanged']);

    await TestBed.configureTestingModule({
      declarations: [DialogPricingListComponent],
      providers: [
        { provide: MAT_DIALOG_DATA, useValue: mockData },
        { provide: MatDialog, useValue: mockDialog },
        { provide: PricingListService, useValue: mockService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(DialogPricingListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges(); // inicializa ngOnInit si existiera y ejecuta constructor
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
