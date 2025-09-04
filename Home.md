import { HttpClient } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { FormGroup } from "@angular/forms";
import { catchError, Observable, of, Subject, switchMap, throwError } from "rxjs";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { environment } from "src/environments/environment";
import { MasterData, MasterDataManagementTenantModel, MasterDataViewModel } from '../masterData';

@Injectable({
  providedIn: 'root'
})

export class MasterDataManagementService extends OmegaServiceBase {
  constructor(private http: HttpClient) {
    super();
  }

  private getTenantsSubject = new Subject<void>();
  getTenantsAction$ = this.getTenantsSubject.asObservable();
  getTenantsChanged(): void {
    this.getTenantsSubject.next();
  }

  getTenants$ = this.getTenantsAction$
    .pipe
    (
      switchMap(() => {

        let UrlPath = environment.omegaConsoleAPIUrl + "Masters/Tenants";

        return this.http.get<string[]>(UrlPath)
          .pipe(

            catchError(err => this.handleHttpErrorDeclarative(err)))
      })
    );

  getMasterData(tenant: string, field: string, value: string): Observable<MasterDataManagementTenantModel[] | EntityTrackerError> {

    if (tenant != "") {

      let url = environment.omegaConsoleAPIUrl + "Masters/" + tenant + "?field=" + field + "&value=" + value;
      return this.http.get<MasterDataManagementTenantModel[]>(url)
        .pipe(
          catchError(err => this.handleHttpError(err))
        );
    }

    else {
      let masterDataTenantModel: MasterDataManagementTenantModel[] = [];
      return of(masterDataTenantModel)
    }
  }
  getMastersList(field: string, tenantOrigin: string, tenantDestination: string): Observable<MasterDataViewModel[] | EntityTrackerError> {

    if (field != "" && tenantOrigin != "" && tenantDestination != "") {

      let url = environment.omegaConsoleAPIUrl + "MastersList/" + "?field=" + field + "&tenantOrigin=" + tenantOrigin + "&tenantDestination=" + tenantDestination;
      return this.http.get<MasterDataViewModel[]>(url)
        .pipe(
          catchError(err => this.handleHttpError(err))
        );
    }

    else {
      let masterDataViewModel: MasterDataViewModel[] = [];
      return of(masterDataViewModel)
    }
  }

  updateMasterData(masterDataTenantModel: MasterDataManagementTenantModel): Observable<void | EntityTrackerError> {
    let url = environment.omegaConsoleAPIUrl + "Masters/";
    return this.http.put<void>(url, masterDataTenantModel)
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }

  deleteMasterData(masterDataTenantModel: MasterDataManagementTenantModel): Observable<void | EntityTrackerError> {
    let url = `${environment.omegaConsoleAPIUrl}Masters/${masterDataTenantModel.tenant}/?field=${masterDataTenantModel.field}&code=${masterDataTenantModel.code}`;
    return this.http.delete<void>(url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }  
  deleteMasterDataCode(masterDataTenantModel: MasterDataManagementTenantModel, code:string | undefined): Observable<void | EntityTrackerError> {
    if(code===undefined || code==='')
    {
      return throwError(() => "code is mandatory");
    }
    let url = `${environment.omegaConsoleAPIUrl}Masters/${masterDataTenantModel.tenant}/?field=${masterDataTenantModel.field}&code=${masterDataTenantModel.code}`;
    return this.http.delete<void>(url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }  
  createMasterData(newMasterDataTenantModel: MasterData[]) {
    let url = environment.omegaConsoleAPIUrl + "Masters/";
    return this.http.post<void>(url, newMasterDataTenantModel)
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }

  private reportRequestedSubject = new Subject<{masterDataForm: FormGroup, fieldType: string | undefined}>();
  reportRequestedAction$ = this.reportRequestedSubject.asObservable();
  reportRequested(masterDataForm: FormGroup, fieldType: string | undefined): void {
    console.log('-- reportRequested() --');
    this.reportRequestedSubject.next({masterDataForm: masterDataForm, fieldType: fieldType});
  }

  report$ = this.reportRequestedAction$
    .pipe
    (
      switchMap(({masterDataForm, fieldType}) => {
        let url = environment.omegaConsoleAPIUrl + "MasterDataReport/?field=" + fieldType + "&tenantOrigin=" + masterDataForm.value['originTenant'] + "&tenantDestination=" + masterDataForm.value['destinationTenant']
        return this.http.get(url, { responseType: 'text', })
          .pipe(
            catchError(err => this.handleHttpErrorDeclarative(err))
          )
      })
    );

  uploadFile(uploadTenant: string, uploadFile: File, uploadDelete: Boolean, uploadDeleteField: string | undefined = undefined) {
    let url = environment.omegaConsoleAPIUrl + "Masters/UploadMasterData/" + uploadTenant 
              + "?deletePreviousData=" + uploadDelete
              + (uploadDeleteField ? `&field=${uploadDeleteField}` : '');
    let formData = new FormData();
    formData.append('file', uploadFile);

    return this.http.post<void>(url, formData)
      .pipe(
        catchError(err => this.handleHttpError(err))
      )
  }
}