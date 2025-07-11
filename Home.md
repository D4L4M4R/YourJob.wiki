import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable, catchError, map, of } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { CarMarketplaceModel } from 'src/app/model/carMarketplaceModel';
import { Marketplace } from '../owners/owner';
import { PartnersService } from 'src/app/partners/partners.service';
import { environment } from 'src/environments/environment';
import { OmegaServiceBase } from 'src/app/core/omegaServiceBase.service';

@Injectable({
  providedIn: 'root'
})
export class CarMarketplaceService extends OmegaServiceBase {

  constructor(private http: HttpClient, private partnersService: PartnersService) { super(); }

  GetCarmarketplacesList(): Observable<Marketplace[] | EntityTrackerError> {
    let url = `${environment.omegaConsoleAPIUrl}CarMarketplace`;
    return this.http.get<CarMarketplaceModel[]>(url).pipe(
      map(response => response.map(
        carMarketplacesApi => new Marketplace('',carMarketplacesApi.name, carMarketplacesApi.Id.toString()+"$"+carMarketplacesApi.marketplaceType)
      )),
      catchError(err => this.handleHttpError(err))
    )
  }

  //TODO refactor
  GetCarmarketplacesFullList(): Observable<CarMarketplaceModel[] | EntityTrackerError> {
    let url = `${environment.omegaConsoleAPIUrl}CarMarketplace`;
    return this.http.get<CarMarketplaceModel[]>(url).pipe(
      catchError(err => this.handleHttpError(err))
    )
  }

  MapCombo(type:string) : Observable< Marketplace[] | EntityTrackerError>  
  {
    let list: Marketplace[] = [];
    let value: Marketplace;
   
    switch (type) {

      case "Mock":
        value = new Marketplace("", "MOCK", "MOCK");
        list.push(value);
        return of(list);        

      case "IDF":
        value = new Marketplace("", "IDF", "IDF");
        list.push(value);
        return of(list);

      case "Amz":
        value = new Marketplace("","A1RKKUPIHCS9HS - AmzES", "A1RKKUPIHCS9HS");
        list.push(value);

        value = new Marketplace("", "APJ6JRA9NG5V4  - AmzIT","APJ6JRA9NG5V4");
        list.push(value);

        value = new Marketplace("", "A13V1IB3VIYZZH - AmzFR","A13V1IB3VIYZZH");
        list.push(value);

        value = new Marketplace("", "A1PA6795UKMFR9 - AmzDE","A1PA6795UKMFR9");
        list.push(value);

        value = new Marketplace("", "A1F83G8C2ARO7P - AmzUK", "A1F83G8C2ARO7P");
        list.push(value);

        value = new Marketplace("", "A1805IZSGTT6HS - AmzNL", "A1805IZSGTT6HS");
        list.push(value);
        return of(list);

      case "Partner":
        return this.partnersService.getPartnersCombo();

      default:
        alert("No Marketplaces found. Please contact support");
        return of(list)        
    }
  }
}
