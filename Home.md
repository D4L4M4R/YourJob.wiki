Ahora este:

import { HttpClient } from "@angular/common/http";
import { catchError, map, switchMap, Subject, of } from "rxjs";
import { Injectable } from "@angular/core";
import { environment } from "src/environments/environment";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { PaginatedStockReport, StockReport, StockReportCriteria } from "./stockReport";

@Injectable({
  providedIn: 'root'
})
export class StockReportService extends OmegaServiceBase {
  constructor(private http: HttpClient) {
    super();
  }

  private srCriteriaSubject = new Subject<StockReportCriteria>();
  srCriteriaChangeAction$ = this.srCriteriaSubject.asObservable();

  criteriaChanged(stockReportCriteria: StockReportCriteria) {
    this.srCriteriaSubject.next(stockReportCriteria);
  }

  stockReportSearch$ = this.srCriteriaChangeAction$
    .pipe
    (
      switchMap(stockReportCriteria => {
        if(stockReportCriteria.ownerId ===undefined || stockReportCriteria.ownerId ==='')
        {
          let data = new PaginatedStockReport();
          data.paginatedInfo = {
            totalCount: 0,
            offset: 0,
            pageSize: 10,
            totalPages: 0,
            nextPageLink:"",
            direction:1,
            fields:"",
            previousPageLink:"",
            search:"",
            sort:""
          }; 
          data.results = [];
          return of(data);
        }
        let path = environment.omegaConsoleAPIUrl + "ReportData/?countrysource=" + stockReportCriteria.ownerId + "&page=" + stockReportCriteria.page + "&pageSize=" + stockReportCriteria.pageSize;
        return this.http.get<StockReport[]>(path, { observe: 'response' })
          .pipe(
            map((response) => (
              {
                paginatedInfo: response.headers.get('X-Pagination') !== null && response.headers.get('X-Pagination') !== '' ? JSON.parse(response.headers.get('X-Pagination')!) : { pageSize: 10, totalCount: 0, totalPages: 0 },
                results: response.body?.map(stockReportModel => ({
                  ...stockReportModel,
                } as StockReport
                ))
              }) as PaginatedStockReport),
            catchError(err => this.handleHttpErrorDeclarative(err)))
      })
    );

  private reportRequestedSubject = new Subject<string>();
  reportRequestedAction$ = this.reportRequestedSubject.asObservable();
  reportRequested(ownerId: string): void {
    this.reportRequestedSubject.next(ownerId);
  }

  report$ = this.reportRequestedAction$
    .pipe
    (      
      switchMap(ownerId => {

        let url = environment.omegaConsoleAPIUrl + "Stock/"+ownerId+"/Report";
        return this.http.get(url, { responseType: 'text' })
          .pipe(
            catchError(err => this.handleHttpErrorDeclarative(err))
          )
      })
    );
}