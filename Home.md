Me ayudas con este?

import { HttpClient } from "@angular/common/http";
import { catchError, switchMap, Subject, map } from "rxjs";
import { Injectable } from "@angular/core";
import { environment } from "src/environments/environment";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { PaginatedTransaction, ITransaction, TransactionsCriteria, PagedResultTransaction } from "./transaction";

@Injectable({
  providedIn: 'root'
})

export class TransactionsService extends OmegaServiceBase {

  constructor(private http: HttpClient) {
    super();
  }

  private transactionsSubject = new Subject<TransactionsCriteria>();
  transactionsAction$ = this.transactionsSubject.asObservable();
  transactionsCriteriaChanged(transactionsCriteria: TransactionsCriteria): void {
    this.transactionsSubject.next(transactionsCriteria);
  }

  transactions$ = this.transactionsAction$
    .pipe
    (
      switchMap(transactionsCriteria => {
        console.log("dentro");
        let path = environment.omegaConsoleAPIUrl + "Owners/"+transactionsCriteria.owner+"/Transactions?orderId=" + transactionsCriteria.orderId + 
          "&offset=" + transactionsCriteria.offset + "&elementsNumber=" + transactionsCriteria.elementsNumber;
        return this.http.get<PagedResultTransaction>(path, { observe: 'response'})
          .pipe(
            map(response => (
              {
                paginatedInfo: response.headers.get('X-Pagination') !== null && response.headers.get('X-Pagination') !== '' ? JSON.parse(response.headers.get('X-Pagination')!) : { pageSize: 10, totalCount: 0, totalPages: 0 },
                results: response.body?.results.map(transaction => ({
                  ...transaction
                } as ITransaction))
              }) as PaginatedTransaction),
            catchError(err => this.handleHttpErrorDeclarative(err)))
      })
    );
}