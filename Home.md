import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { OrderService } from './orders.service';
import { TestBed } from '@angular/core/testing';
import { environment } from 'src/environments/environment';
import { OrderStatusData } from './orderDetail/changeStatus/changeOrderStatusData';
import { OrderStatus } from '../enums/enumOrderStatus';
import { IOrderViewModel } from './orderDetail/orderViewModel';

describe('OrderService extended tests', () => {
  let service: OrderService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [OrderService],
    });

    service = TestBed.inject(OrderService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should call changeMKOrderId', () => {
    service.changeMKOrderId('ES', 123, 'omega-001', 'market-id-22').subscribe();
    const req = httpMock.expectOne(
      `${environment.omegaConsoleAPIUrl}Owners/ES/Orders/123/ChangeMKOrderId?omegaId=omega-001`
    );
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toBe(JSON.stringify('market-id-22'));
    req.flush(null);
  });

  it('should call getOrder and return order view model', () => {
    const mockOrder: IOrderViewModel = { id: 1, owner: 'ES' } as IOrderViewModel;
    service.getOrder('ES', 1).subscribe((res) => {
      expect(res).toEqual(mockOrder);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/Orders/1`);
    expect(req.request.method).toBe('GET');
    req.flush(mockOrder);
  });

  it('should call orderDeliveryKmsChange', () => {
    const mockOrder: IOrderViewModel = { id: 1, owner: 'ES' } as IOrderViewModel;

    service.orderDeliveryKmsChange(mockOrder).subscribe();

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Owners/ES/Orders/1`);
    expect(req.request.method).toBe('PATCH');
    req.flush({});
  });

  it('should patch new status with correct operations', () => {
    const mockData: OrderStatusData = {
      newStatusType: OrderStatus.Delivered.Description,
      kmatDelivery: 12000,
    } as OrderStatusData;

    service.patchNewStatus('123', mockData).subscribe();

    const req = httpMock.expectOne(`${environment.uriOmega}Orders/123`);
    expect(req.request.method).toBe('PATCH');
    expect(req.request.body.some((op: any) => op.path.includes('kMatDelivery'))).toBeTrue();
    req.flush({});
  });

  it('should call exchange and post data', () => {
    const exchangeDTO = {
      omegaId: 'OID123',
      countrySource: 'ES',
    };

    service.exchange(exchangeDTO as any).subscribe();

    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID123/Exchange?countrySource=ES`);
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toBe(JSON.stringify(exchangeDTO));
    req.flush(null);
  });
});
