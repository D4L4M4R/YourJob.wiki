Este test:

  it('should fetch stock report data when valid ownerId is provided', (done) => {
    const mockData = [{ id: '1', stock: 100 }];
    const mockPagination = {
      pageSize: 10,
      totalCount: 1,
      totalPages: 1
    };

    const criteria: StockReportCriteria = {
      ownerId: 'ES',
      page: 1,
      pageSize: 10
    };

    service.stockReportSearch$.subscribe(data => {
      expect(data.results.length).toBe(1);
      expect(data.results[0].Id).toBe('1');
      expect(data.paginatedInfo?.totalCount).toBe(1);
      done();
    });

    service.criteriaChanged(criteria);

    const req: TestRequest = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}ReportData/?countrysource=ES&page=1&pageSize=10`);
    expect(req.request.method).toBe('GET');

    req.flush(mockData, {
      headers: {
        'X-Pagination': JSON.stringify(mockPagination)
      }
    });
  });


Me devuelve este error:

[StockReportService](http://localhost:9876/context.html?spec=StockReportService) > [should fetch stock report data when valid ownerId is provided](http://localhost:9876/context.html?spec=StockReportService%20should%20fetch%20stock%20report%20data%20when%20valid%20ownerId%20is%20provided)
Expected undefined to be '1'.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/reports/stock/stockReport.service.spec.ts:57:34)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)