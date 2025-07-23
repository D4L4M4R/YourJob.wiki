import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { OrderService } from './orders.service';
import { OrdersCriteria } from './order';
import { environment } from 'src/environments/environment';
import { PaginatedOrder } from './order';
import { OrderSummary } from './orderSummary';

describe('OrderService orders$ and ordersSummary$ observables', () => {
  let service: OrderService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [OrderService]
    });

    service = TestBed.inject(OrderService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should return orders from API when criteria is emitted', () => {
    const mockResponse: PaginatedOrder = {
      results: [{ id: 1, omegaId: 'O123' }],
      currentPage: 1,
      pageCount: 1,
      rowCount: 1,
      linkTemplate: '',
      firstRowOnPage: 1,
      lastRowOnPage: 1,
      sort: ''
    };

    service.orders$.subscribe(res => {
      expect(res.results.length).toBe(1);
      expect(res.results[0].omegaId).toBe('O123');
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    criteria.pageNumber = 0;
    criteria.pageSize = 10;
    criteria.orderId = '123';
    service.criteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/Orders?orderId=123&pageSize=10&page=1`);
    expect(req.request.method).toBe('GET');
    req.flush({ ...mockResponse });
  });

  it('should handle HTTP error in orders$ stream', () => {
    service.orders$.subscribe({
      next: () => fail('Should not emit next'),
      error: (error) => expect(error).toBeTruthy()
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    criteria.pageNumber = 0;
    criteria.pageSize = 10;
    criteria.orderId = '123';
    service.criteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/Orders?orderId=123&pageSize=10&page=1`);
    req.flush('Error loading orders', { status: 500, statusText: 'Internal Server Error' });
  });

  it('should return order summary from API when criteria is emitted', () => {
    const mockSummary: OrderSummary[] = [
      { orderStatus: 'created', countrySource: 'ES', ordersCount: 2, position: 1, selected: false }
    ];

    service.ordersSummary$.subscribe(summary => {
      expect(summary.length).toBe(1);
      expect(summary[0].orderStatus).toBe('created');
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    service.summaryCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES`);
    expect(req.request.method).toBe('GET');
    req.flush(mockSummary);
  });

  it('should handle HTTP error in ordersSummary$ stream', () => {
    service.ordersSummary$.subscribe({
      next: () => fail('Should not emit next'),
      error: (error) => expect(error).toBeTruthy()
    });

    const criteria = new OrdersCriteria('ES', 'ES');
    service.summaryCriteriaChanged(criteria);

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/OrdersSummary?countryCountryCodes=ES`);
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});
