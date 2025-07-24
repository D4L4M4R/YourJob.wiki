const req = httpMock.expectOne((req) =>
  req.url === `${environment.omegaConsoleAPIUrl}Owners/ES/Orders` &&
  req.params.get('orderId') === '123' &&
  req.params.get('countryCountryCodes') === 'ES' &&
  req.params.get('pageSize') === '10' &&
  req.params.get('page') === '1'
);
