it('should return orders from API when criteria is emitted', () => {
  const mockResponse: PaginatedOrder = {
    results: [{
      id: 1, omegaId: 'O123',
      owner: '',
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
        price: 1,
        yearKms: 1000,
        termInMonths: 12,
        monthFee: 123,
        currency: '€'
      },
      customer: {
        Id: 0,
        AddressLine1: '',
        AddressLine2: '',
        AddressLine3: '',
        BuyerName: '',
        BuyerGivenName: '',
        BuyerMiddleName: '',
        BuyerSurname1: '',
        BuyerSurname2: '',
        Name: '',
        GivenName: '',
        MiddleName: '',
        Surname1: '',
        Surname2: '',
        Phone: '',
        City: '',
        CountryCode: '',
        District: '',
        County: '',
        PostalCode: '',
        StateOrRegion: '',
        AddressType: '',
        Email: '',
        IdCard: '',
        Gender: '',
        Nationality: '',
        Province: '',
        Occupation: '',
        StreetName: '',
        StreetType: '',
        BirthDate: ''
      },
      campaignInfo: {
        campaignCountryId: '',
        campaignParentBrandModel: '',
        campaignGroupEngineType: '',
        campaignGroupConfiguration: '',
        campaignOmegaId: '',
        campaignName: ''
      }
    }],
    currentPage: 1,
    pageCount: 1,
    rowCount: 1,
    linkTemplate: '',
    firstRowOnPage: 1,
    lastRowOnPage: 1,
    sort: '',
    pageSize: 0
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

  const req = httpMock.expectOne((request) =>
    request.url === `${environment.omegaConsoleAPIUrl}Owners/ES/Orders` &&
    request.params.get('orderId') === '123' &&
    request.params.get('countryCountryCodes') === 'ES' &&
    request.params.get('pageSize') === '10' &&
    request.params.get('page') === '1'
  );

  expect(req.request.method).toBe('GET');
  req.flush({
    body: mockResponse,
    ...mockResponse
  });
});
