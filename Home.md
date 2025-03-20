Tengo en Angular este interceptor:

import { HttpEvent, HttpHandler, HttpInterceptor, HttpRequest } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable, finalize } from 'rxjs';
import { LoaderService } from './loader.service';
import { environment } from 'src/environments/environment';

@Injectable({
  providedIn: 'root'
})
export class LoaderInterceptor implements HttpInterceptor {
  private excludeActions:string[] = [
    `${environment.omegaConsoleAPIUrl}Logs/Count`,
    `${environment.omegaConsoleAPIUrl}Logs/GetActivityLogs`,
    `${environment.omegaConsoleAPIUrl}Logs/GetMaxActivityLogId`,
    `${environment.omegaConsoleAPIUrl}CountryOperations`
    
  ]
  private count = 0;
  private finished:boolean=false;
  constructor(private loaderService:LoaderService) { 
  }
  intercept(req: HttpRequest<any>, next : HttpHandler): Observable<HttpEvent<any>> {
    this.finished = false;
    this.count++;
    if(this.excludeActions.indexOf(req.url)===-1)
    {
      //Show it after 300 miliseconds
      setTimeout(() => {      

        if(this.finished===false)
        {
          this.loaderService.isLoading.next(true);        
        }     
      }, 300);
    }
    else
    {
      this.finished = true;
    }
    
    return next.handle(req).pipe(
      //When complete or error
      finalize(
        () => {
          this.count--;
          if(this.count<=0)
          {
            this.finished = true;
            this.loaderService.isLoading.next(false);
          }
        }
      )
    );
  }
}

Y este servicio:

import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable, Subject, catchError, concatMap, map, of, switchMap } from 'rxjs';
import { OmegaServiceBase } from 'src/app/core/omegaServiceBase.service';
import { environment } from 'src/environments/environment';
import { DateRange, LogHome, LogModel, LogsHome } from './log';
import { LogCountVM } from '../errors-counter/logCountVM';
import { countryOperations } from '../countries-data/countryOperations';

@Injectable({
  providedIn: 'root'
})
export class HomeLogsService extends OmegaServiceBase {

  constructor(private http: HttpClient) { 
    super();
  }

  private searchLastLogSubject = new Subject<any>();
  searchLastLogAction$ = this.searchLastLogSubject.asObservable();

  checkLastLog(): void {
    this.searchLastLogSubject.next('');
  }

  private searchErrorsCountSubject = new Subject<any>();
  searchErrorsCountAction$ = this.searchErrorsCountSubject.asObservable();

  checkErrors(): void {
    this.searchErrorsCountSubject.next('');
  }

  private searchCountryOperationsSubject = new Subject<DateRange>();
  searchCountryOperationsAction$ = this.searchCountryOperationsSubject.asObservable();

  checkCountryOperations(dateRange:DateRange): void {
    this.searchCountryOperationsSubject.next(dateRange);
  }


  private _currentId: number = 0;
  public get currentId(): number {
    return this._currentId;
  }
  public set currentId(value: number) {
    this._currentId = value;
  }
 
  logsFromHome$ = 
      this.getLastLogId().pipe(
      switchMap(newId => {
        if (this.currentId !== newId) {
          this.currentId = newId;    
          return this.getLogs().pipe(
            map( data => {
              return <LogsHome>{
                logs: data,
                newData: true
              };
            })
          )
        }
        else {
          return of(<LogsHome>{
            logs: undefined,
            newData: false
          });
        }
      })     
    );
  
  getLogs(): Observable<LogHome[]> {
    let urlPath = environment.omegaConsoleAPIUrl + `Logs/GetActivityLogs`;
    return this.http.get<LogModel[]>(urlPath)
      .pipe(
        map(data => data.map(log => {
          return {
            description: log.description.replace('glyphicon', 'bi')
              .replace('glyphicon-arrow-left', 'bi-arrow-left')
              .replace('glyphicon-arrow-right', 'bi-arrow-right')
              .replace('label label-info', 'badge bg-secondary')
              .replace('label label-success', 'badge bg-success'),
            idPadded: log.id.toString().padStart(6, '0'),
            id: log.id,
            dateString: log.date
          } as LogHome;
        })),
        catchError(err => this.handleHttpErrorDeclarative(err)));
  }
  getLastLogId() {
    let searchLastId$ =  this.searchLastLogAction$
      .pipe(
        switchMap(() => {
          let urlPath = environment.omegaConsoleAPIUrl + `Logs/GetMaxActivityLogId`;
          return this.http.get<number>(urlPath)
            .pipe(
              catchError(err => this.handleHttpErrorDeclarative(err)));
        })
      );
      return searchLastId$;
  }
  
  errorsCounter$ =  this.searchErrorsCountAction$
    .pipe(
      switchMap(() => {
        let urlPath = environment.omegaConsoleAPIUrl + `Logs/Count`;
        return this.http.get<LogCountVM>(urlPath)
          .pipe(
            catchError(err => this.handleHttpErrorDeclarative(err)));
      })
    );

  countryOperations$ =  this.searchCountryOperationsAction$
  .pipe(
    switchMap((range) => {      
      let urlPath = environment.omegaConsoleAPIUrl + `CountryOperations?dateFrom=${range.dateFrom}&dateTo=${range.dateTo}`;
      return this.http.get<countryOperations[]>(urlPath)
        .pipe(
          catchError(err => this.handleHttpErrorDeclarative(err)));
    })
  );

  deleteLogs(){
    this.currentId = -1;
    var urlDelete = environment.omegaConsoleAPIUrl + "Logs/";
    return this.http.delete<any>(urlDelete, { observe: 'response'})
    .pipe(            
      map(data => 
        {
          return data.ok
        }),
      catchError(err => this.handleHttpErrorDeclarative(err)));
  }
}


Antes usaba la librería MSAL y funcionaba. Ahora esa funcionalidad la he llevado a un BFF. Todo funciona perfectamente y todas las llamadas a api funcionan, salvo una cosa.
La web nada más cargar mostraba en la página principal un textarea con un log que obtenía de la llamada a la función getLogs.

Ahora cuando carga la página, esa llamada no la hace. Sin embargo, si entro en otra página a través de cualquier menú y luego vuelvo a la página principal, entonce sí que llama a getLogs y carga los datos correctamente.
¿Por qué sucede esto?