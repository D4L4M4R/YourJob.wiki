it('should send exchange request with correct payload', () => {
  const dto: OrderExchangeDTO = {
    omegaId: 'ORD123',
    countrySource: 'ES',
    marketplaceOrderId: 'ORD123',
    reason: 'none',
    status: 'sold',
    cancelOrder: false
  };

  service.exchange(dto).subscribe((res) => {
    expect(res).toBeUndefined(); // Esto será cierto si usamos flush(undefined)
  });

  const req = httpMock.expectOne(`${environment.uriOmega}Orders/ORD123/Exchange?countrySource=ES`);
  expect(req.request.method).toBe('POST');
  expect(JSON.parse(req.request.body)).toEqual(dto);
  expect(req.request.headers.get('Content-Type')).toBe('application/json; charset=utf-8');

  req.flush(undefined); // ✅ Esto evita el error
});
