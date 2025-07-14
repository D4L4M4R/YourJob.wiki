import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController, TestRequest } from '@angular/common/http/testing';
import { StockReportService } from './stock-report.service';
import { environment } from 'src/environments/environment';
import { StockReportCriteria } from './stockReport';

describe('StockReportService', () => {
  let service: StockReportService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [StockReportService]
    });

    service = TestBed.inject(StockReportService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should emit criteriaChanged and return empty PaginatedStockReport if ownerId is empty', (done) => {
    const criteria: StockReportCriteria = {
      ownerId: '',
      page: 1,
      pageSize: 10
    };

    service.stockReportSearch$.subscribe(data => {
      expect(data.results.length).toBe(0);
      expect(data.paginatedInfo.totalCount).toBe(0);
      done();
    });

    service.criteriaChanged(criteria);
  });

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
      expect(data.results[0].id).toBe('1');
      expect(data.paginatedInfo.totalCount).toBe(1);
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

  it('should fetch text report on reportRequested', (done) => {
    const mockText = 'CSV or report content';

    service.report$.subscribe(data => {
      expect(data).toBe(mockText);
      done();
    });

    service.reportRequested('FR');

    const req: TestRequest = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Stock/FR/Report`);
    expect(req.request.method).toBe('GET');
    expect(req.request.responseType).toBe('text');

    req.flush(mockText);
  });
});
