  it('should send exchange request with correct payload', () => {
    const dto: OrderExchangeDTO= {
      omegaId: 'ORD123',
      countrySource: 'ES',
      marketplaceOrderId: 'ORD123',
      reason: 'none',
      status: 'sold',
      cancelOrder: false
    };

    service.exchange(dto).subscribe((res) => {
      expect(res).toBeUndefined();
    });

    const req = httpMock.expectOne(`${environment.uriOmega}Orders/ORD123/Exchange?countrySource=ES`);
    expect(req.request.method).toBe('POST');
    expect(JSON.parse(req.request.body)).toEqual(dto);
    expect(req.request.headers.get('Content-Type')).toBe('application/json; charset=utf-8');

    req.flush({});
  });


Me dice esto:

Expected Object({  }) to be undefined.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orders.service.spec.ts:435:19)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)