import { OrderService } from './orders.service';
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { OrderStatus } from '../enums/enumOrderStatus';
import { OrderStatusData } from './orderDetail/changeStatus/changeOrderStatusData';
import { environment } from 'src/environments/environment';

describe('OrderService patchNewStatus cases', () => {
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

  it('should send correct patch for Delivered status', () => {
    const data = new OrderStatusData(OrderStatus.Delivered.Description, '', '', '12345');

    service.patchNewStatus('OID1', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID1`);
    expect(req.request.method).toBe('PATCH');

    const patch = req.request.body;
    expect(patch.some((p: any) => p.path === '/kMatDelivery')).toBeTrue();
    expect(patch.some((p: any) => p.path === '/orderStatus')).toBeTrue();
    req.flush({});
  });

  it('should send correct patch for ReturnRequestInformed status', () => {
    const data = new OrderStatusData(
      OrderStatus.ReturnRequestInformed.Description,
      '', '', '', '', '', '', '', '',
      '', '', '45678', 'Scratches'
    );
    data.returnOutcome = 'Approved';

    service.patchNewStatus('OID2', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID2`);
    expect(req.request.method).toBe('PATCH');

    const patch = req.request.body;
    expect(patch.find((p: any) => p.path === '/returnOutcome').value).toBe('Approved');
    expect(patch.find((p: any) => p.path === '/kMRunatReturnRequestDay').value).toBe('45678');
    expect(patch.find((p: any) => p.path === '/damageConditions').value).toBe('Scratches');
    req.flush({});
  });

  it('should send correct patch for DeliveryDateConfirmed status', () => {
    const data = new OrderStatusData(OrderStatus.DeliveryDateConfirmed.Description);
    data.estimatedDeliveryDate = '2025-12-25';
    data.vehicleReadinessDate = '2025-12-31';
    data.iban = 'ES9820385778983000760236';
    data.contractId = 'C1234';
    data.numberPlate = '1234ABC';

    service.patchNewStatus('OID3', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID3`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/estimatedDeliveryDate')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/vehicleReadinessDate')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/iBAN')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/contractId')).toBeTruthy();
    expect(patch.find((p: any) => p.path === '/numberPlate')).toBeTruthy();
    req.flush({});
  });

  it('should send correct patch for CreditRiskInitiated status with email', () => {
    const data = new OrderStatusData(OrderStatus.CreditRiskInitiated.Description, 'client@email.com');

    service.patchNewStatus('OID4', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID4`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/customerInformation/email').value).toBe('client@email.com');
    req.flush({});
  });

  it('should send correct patch for Validated status with defaultCountryUri', () => {
    const data = new OrderStatusData(OrderStatus.Validated.Description);
    data.defaultCountryUri = 'https://country-uri';

    service.patchNewStatus('OID5', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID5`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/localContractPlatformURL').value).toBe('https://country-uri');
    req.flush({});
  });

  it('should send correct patch for ReturnRequested status with reason', () => {
    const data = new OrderStatusData(OrderStatus.ReturnRequested.Description);
    data.returnReason = 'Cliente equivocado';

    service.patchNewStatus('OID6', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID6`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/returnReason').value).toBe('Cliente equivocado');
    req.flush({});
  });

  it('should send cancelationReason if IsCanceled is true', () => {
    const data = new OrderStatusData(OrderStatus.RejectedByCustomer.Description);
    data.cancelationReason = 'El cliente no lo quería';

    service.patchNewStatus('OID7', data).subscribe();
    const req = httpMock.expectOne(`${environment.uriOmega}Orders/OID7`);
    const patch = req.request.body;

    expect(patch.find((p: any) => p.path === '/cancelationReason').value).toBe('El cliente no lo quería');
    req.flush({});
  });
});
