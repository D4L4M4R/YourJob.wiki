it('should return an order from callSearch', () => {
  const criteria = new OrdersCriteria('ES', 'ES');
  criteria.orderId = 'ORD-123';

  const mockOrder = {
    id: 1,
    omegaId: 'ORD-123',
    owner: 'ES',
    numberPlate: '',
    marketplace: '',
    mkOrderId: '',
    mkItemOrderId: '',
    orderStatus: '',
    cancelationReason: '',
    insuranceReference: '',
    orderHeaderPurchaseDate: '',
    orderHeaderTimeAgoPurchaseDate: '',
    countryValidationDate: '',
    alert: false,
    timeAgoValidationDate: '',
    orderHeaderLastUpdateDate: '',
    lastUpdateOmega: '',
    previousOrderStatus: '',
    orderPricingInfo: {
      price: 0,
      yearKms: 0,
      termInMonths: 0,
      monthFee: 0,
      currency: ''
    },
    customer: {} as any,
    campaignInfo: {} as any
  };

  service.callSearch(criteria).subscribe((res) => {
    expect(res).toEqual(mockOrder);
  });

  const req = httpMock.expectOne(
    `${environment.omegaConsoleAPIUrl}Owners/ES/Orders/ORD-123`
  );
  expect(req.request.method).toBe('GET');
  req.flush(mockOrder);
});
