Tengo owner.service.ts:

import { HttpClient, HttpHeaders } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable, catchError, retry, of } from "rxjs";
import { OmegaServiceBase } from "../core/omegaServiceBase.service";
import { OwnerModel } from "../model/ownerModel";
import { EntityTrackerError } from "../core/entityTrackerError";
import { environment } from "../environments/environment";

@Injectable({
  providedIn: 'root'
})
export class OwnerService extends OmegaServiceBase {

  private url = `${environment.omegaConsoleAPIUrl}Owners/`;
  private urlOmegaApi = `${environment.uriOmega}Owners/`;
  constructor(private http: HttpClient) {
    super();
  }


  getOwners(): Observable<OwnerModel[] | EntityTrackerError>{
    return this.http.get<OwnerModel[]>(this.url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  // Get one product
  // Since we are working with a json file, we can only retrieve all products
  // So retrieve all products and then find the one we want using 'map'
  getOwner(code: string): Observable<OwnerModel | EntityTrackerError> {
    if(code==='0')
    {
      return of(new OwnerModel(0,undefined,undefined,undefined,undefined,undefined));
    }
    return this.http.get<OwnerModel>(this.url+code)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }
  saveOwner(value: OwnerModel):Observable<OwnerModel | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.post<OwnerModel>(this.url,value,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updateOwner(value: OwnerModel): Observable<OwnerModel | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.countryCode;
    const url = `${this.url}${countryCode}`;
    return this.http.put<OwnerModel>(url, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  deleteOwner(ownerCode: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${this.url}${ownerCode}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
  deleteOwnerInfo(ownerCode: string): Observable<void | EntityTrackerError> {
    return this.http.delete<void>(`${this.urlOmegaApi}${ownerCode}`)
    .pipe(
      retry(3), // retry a failed request up to 3 times
      catchError(err => this.handleHttpError(err))
    );
  }
}

owner.module.ts:

import { CommonModule } from "@angular/common";
import { NgModule } from "@angular/core";
import { ReactiveFormsModule, FormsModule } from "@angular/forms";
import { MatChipsModule } from "@angular/material/chips";
import { MatNativeDateModule } from "@angular/material/core";
import { MatDialogModule } from "@angular/material/dialog";
import { MatFormFieldModule } from "@angular/material/form-field";
import { MatIconModule } from "@angular/material/icon";
import { MatSortModule } from "@angular/material/sort";
import { RouterModule } from "@angular/router";
import { ConvertToSpacesPipe } from "../core/convert-to-spaces.pipe";
import { SharedModule } from "../shared/shared.module";
import { OwnerDetailComponent } from "./owner-detail.component";
import { OwnerListComponent } from "./owner-list.component";
import { OwnerGuard } from "./owner.guard";
import { OwnersResolver } from "./owners-resolver.service";
import { OwnersComponent } from "./owners.component";

import { MatTableModule } from "@angular/material/table";
import { MatTabsModule } from "@angular/material/tabs";
import { MatPaginatorModule } from "@angular/material/paginator";
import { MatDatepickerModule } from "@angular/material/datepicker";
import { MatExpansionModule } from "@angular/material/expansion";
import { MatAutocompleteModule } from "@angular/material/autocomplete";
import { MatInputModule } from "@angular/material/input";
import { MatSelectModule } from "@angular/material/select";
import { HttpClientModule } from "@angular/common/http";

@NgModule({
  declarations: [
    OwnerListComponent,
    OwnerDetailComponent,
    OwnersComponent,
    ConvertToSpacesPipe,
  ],
  imports: [
    SharedModule,
    MatTableModule,
    MatTabsModule,
    MatPaginatorModule,
    CommonModule,
    ReactiveFormsModule,
    MatDatepickerModule,
    MatSelectModule,
    MatNativeDateModule,
    MatIconModule,
    MatSortModule,
    FormsModule,
    MatInputModule,
    MatAutocompleteModule,
    MatExpansionModule,
    MatFormFieldModule,
    MatDialogModule,
    MatChipsModule,
    HttpClientModule,
    //OwnersModule,
    RouterModule.forChild([
      {
        path: '',
        component: OwnerListComponent
      },
      // {
      //   path: ':code',
      //   canActivate: [OwnerGuard],
      //   component: OwnerDetailComponent,
      //   resolve: { ownerDataResolver: OwnersResolver },
      // },
    ])
  ]
})
export class OwnerModule { }

app.routes.ts:

import { Routes } from '@angular/router';

export const routes: Routes = [
    {
        path: 'owners',
        //canActivate: [AuthGuard],
        data: { preload: false, roles: ['GlobalAdmin'] },
        loadChildren: () =>
            import('./owners/owner.module').then(m => m.OwnerModule)
    },
];


app.config.ts:

import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideZoneChangeDetection({ eventCoalescing: true }), provideRouter(routes)]
};


Y cuando navego a la ruta http://localhost:4200/Owners me da este error en el navegador

ERROR NullInjectorError: R3InjectorError(_OwnerModule)[_OwnerService -> _OwnerService -> _HttpClient -> _HttpClient]: 
  NullInjectorError: No provider for _HttpClient!
    at NullInjector.get (core.mjs:1651:21)
    at R3Injector.get (core.mjs:2175:27)
    at R3Injector.get (core.mjs:2175:27)
    at injectInjectorOnly (core.mjs:1107:36)
    at Module.ɵɵinject (core.mjs:1113:40)
    at Object.OwnerService_Factory [as factory] (owner.service.ts:12:26)
    at core.mjs:2288:35
    at runInInjectorProfilerContext (core.mjs:879:5)
    at R3Injector.hydrate (core.mjs:2287:11)
    at R3Injector.get (core.mjs:2166:23)