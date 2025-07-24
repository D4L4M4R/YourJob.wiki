it('should include all possible search parameters in orders$ request', () => {
  const criteria = new OrdersCriteria('ES', 'ES');
  criteria.orderId = '123';
  criteria.purchaseRangeStart = '2024-01-01';
  criteria.purchaseRangeEnd = '2024-01-31';
  criteria.lastUpdateRangeStart = '2024-02-01';
  criteria.lastUpdateRangeEnd = '2024-02-15';
  criteria.marketplaceDelegationId = 'MKD123';
  criteria.status = 'created';
  criteria.campaignId = 'CMP123';
  criteria.customerVehicle = 'Toyota';
  criteria.haveInsuranceReference = 'on';
  criteria.insuranceReference = 'IR123';
  criteria.havePlateNumber = 'on';
  criteria.plateNumber = '1234XYZ';
  criteria.dates = '2024-03-01';
  criteria.countryCampaignId = 'CCID123';
  criteria.pageNumber = 0;
  criteria.pageSize = 10;
  criteria.orderBy = 'purchaseDate';
  criteria.orderDirection = 'desc';

  service.orders$.subscribe({
    next: (res) => {
      expect(res).toBeTruthy();
      expect(res.results.length).toBe(0);
    },
    error: (err) => {
      fail('Unexpected error: ' + JSON.stringify(err));
    }
  });

  service.criteriaChanged(criteria);

  const req = httpMock.expectOne((request) => {
    const p = request.params;
    return (
      request.url === `${environment.omegaConsoleAPIUrl}Owners/ES/Orders` &&
      p.get('orderId') === '123' &&
      p.get('purchaseDateFrom') === '2024-01-01' &&
      p.get('purchaseDateTo') === '2024-01-31' &&
      p.get('CreationDateFrom') === '2024-02-01' &&
      p.get('CreationDateTo') === '2024-02-15' &&
      p.get('marketplaceDelegationId') === 'MKD123' &&
      p.get('Status') === 'created' &&
      p.get('campaignIdString') === 'CMP123' &&
      p.get('searchString') === 'Toyota' &&
      p.get('searchInsuranceReference') === 'true' &&
      p.get('insuranceReference') === 'IR123' &&
      p.get('searchPlateNumber') === 'true' &&
      p.get('plateNumber') === '1234XYZ' &&
      p.get('datetime') === '2024-03-01' &&
      p.get('countryCampaignId') === 'CCID123' &&
      p.get('pageSize') === '10' &&
      p.get('page') === '1' &&
      p.get('orderBy') === 'purchaseDate' &&
      p.get('orderByDesc') === 'true'
    );
  });

  req.flush({
    results: [],
    currentPage: 1,
    pageCount: 1,
    rowCount: 0,
    linkTemplate: '',
    firstRowOnPage: 1,
    lastRowOnPage: 1,
    sort: '',
    pageSize: 10
  });
});
