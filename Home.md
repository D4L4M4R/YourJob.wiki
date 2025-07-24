it('should send exchange request with correct payload', () => {
  const dto = {
    omegaId: 'ORD123',
    countrySource: 'ES',
    mkOrderId: 'MK123',
    mkItemOrderId: 'ITEM456',
    campaignOmegaId: 'CAMP789',
    owner: 'ES'
  };

  service.exchange(dto).subscribe((res) => {
    expect(res).toBeUndefined(); // ya que devuelve void
  });

  const req = httpMock.expectOne(`${environment.uriOmega}Orders/ORD123/Exchange?countrySource=ES`);
  expect(req.request.method).toBe('POST');
  expect(JSON.parse(req.request.body)).toEqual(dto);
  expect(req.request.headers.get('Content-Type')).toBe('application/json; charset=utf-8');

  req.flush({});
});
